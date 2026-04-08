# Attempt 1: Pixel 4 上使用 Droidot Fuzz `qb.blogfuzz.apk`

## 目标

本次尝试的目标是把 Droidot 跑到一台 Pixel 4 真机上，对 `qb.blogfuzz.apk` 中的 native JNI 入口进行 fuzz，并记录从 root 检查、环境安装、APK 准备、调试验证到正式 fuzz 的完整过程。

## 设备与环境

- 工作目录：`/home/tsn/fuzz/droidot`
- 设备：Pixel 4
- ADB 序列号：`97311FFAZ004H2`
- Android 版本：10
- CPU ABI：`arm64-v8a`
- Droidot 运行方式：通过 ADB 把 harness、APK、AFL++ 组件推到 `/data/local/tmp/` 后在设备端执行
- 底层 fuzzer：AFL++ `afl-fuzz`，Frida mode，参数 `-O`

## 1. Root 与设备连通性检查

先确认设备能被 ADB 识别：

```bash
adb devices
```

确认输出中有：

```text
97311FFAZ004H2	device
```

然后检查 Magisk root：

```bash
adb -s 97311FFAZ004H2 shell su -c 'id'
```

成功输出：

```text
uid=0(root) gid=0(root) groups=0(root) context=u:r:magisk:s0
```

设备基础信息：

```bash
adb -s 97311FFAZ004H2 shell 'getprop ro.product.model; getprop ro.product.cpu.abi; getprop ro.build.version.release'
```

输出：

```text
Pixel 4
arm64-v8a
10
```

## 2. 安装 Droidot 需要的设备端 Termux 工具链

Droidot 会在手机端编译 harness，代码里硬编码使用：

```text
/data/data/com.termux/files/usr/bin/g++
/data/data/com.termux/files/usr/lib/libc++_shared.so
```

一开始设备上没有 `/data/data/com.termux`，所以先下载仓库预期的 Termux bundle：

```bash
wget -q --show-progress -O emulator/com.termux.tar.gz https://zenodo.org/records/15700387/files/com.termux.tar.gz
adb -s 97311FFAZ004H2 push emulator/com.termux.tar.gz /data/local/tmp/
```

解压到设备端 `/data/data`：

```bash
adb -s 97311FFAZ004H2 shell "su -c 'cd /data/data && toybox tar xzf /data/local/tmp/com.termux.tar.gz'"
adb -s 97311FFAZ004H2 shell "su -c 'chmod -R a+rx /data/data/com.termux'"
```

验证 `g++`：

```bash
adb -s 97311FFAZ004H2 shell "su -c '/data/data/com.termux/files/usr/bin/g++ 2>&1 | head -n 5'"
```

成功输出：

```text
g++: error: no input files
```

最后用 Droidot 自己的设备检查逻辑验证：

```bash
python3 - <<'PY'
import adb
print(adb.check_device('97311FFAZ004H2', check_space=True))
PY
```

输出：

```text
OK
```

## 3. 准备目标 APK

用户提供的 APK 位于项目根目录：

```text
qb.blogfuzz.apk
```

读取包名和 app 名称：

```bash
python3 - <<'PY'
from loguru import logger
logger.disable('androguard')
from androguard.core.apk import APK
a = APK('qb.blogfuzz.apk')
print('package=' + a.get_package())
print('app=' + str(a.get_app_name()))
PY
```

结果：

```text
package=qb.blogfuzz
app=BlogFuzz
```

确认 APK 内存在 arm64 native library：

```bash
unzip -l qb.blogfuzz.apk | rg 'lib/.+\.so|classes.dex|AndroidManifest.xml'
```

关键结果：

```text
lib/arm64-v8a/libblogfuzz.so
```

按 Droidot 结构准备目标目录：

```bash
mkdir -p target_APK/qb.blogfuzz
cp qb.blogfuzz.apk target_APK/qb.blogfuzz/base.apk
```

## 4. 静态分析与 JNI 入口选择

本 APK 的 native Java 声明位于：

```text
target_APK/qb.blogfuzz/base/sources/qb/blogfuzz/NativeHelper.java
```

内容关键部分：

```java
public class NativeHelper {
    public native void fuzzMeArray(byte[] bArr);
    public native void fuzzMeWrapper(Wrapper wrapper);

    static {
        System.loadLibrary("blogfuzz");
    }
}
```

用 `nm/readelf` 查看 native 导出符号：

```bash
nm -D --defined-only target_APK/qb.blogfuzz/lib/arm64-v8a/libblogfuzz.so
```

关键结果：

```text
0000000000000a10 T Java_qb_blogfuzz_NativeHelper_fuzzMeArray
0000000000000c44 T Java_qb_blogfuzz_NativeHelper_fuzzMeWrapper
```

本次优先选择 `fuzzMeArray(byte[])`，因为 `byte[]` 是 Droidot 默认 fuzzable 类型；`fuzzMeWrapper(Wrapper)` 是自定义对象参数，默认 harness 不直接支持。

## 5. 手动补充签名与 offset

项目的 qdox native signature extractor 在这个 APK 上卡住，因此手动写入签名：

```text
target_APK/qb.blogfuzz/signatures_pattern.txt
```

内容：

```text
Java_qb_blogfuzz_NativeHelper_fuzzMeArray void:byte[]
```

Droidot 的 JNIOffset 工具在 Pixel 4 Android 10 上失败，原因是脚本默认使用 `/apex/com.android.art/lib64`，但 Android 10 的 `libart.so` 位于：

```text
/apex/com.android.runtime/lib64/libart.so
```

由于 `libblogfuzz.so` 直接导出了 JNI 符号，可以从 `readelf` 得到偏移：

```text
0x0a10 = 2576
```

手动写入：

```text
target_APK/qb.blogfuzz/signatures_libraries_offsets.txt
```

内容：

```text
Java_qb_blogfuzz_NativeHelper_fuzzMeArray void:byte[] libblogfuzz.so 2576
```

## 6. Android 10 兼容性修复

为兼容 Pixel 4 Android 10，修改 `fuzzing/fuzzing_one.sh`，把 ART runtime 路径从：

```sh
/apex/com.android.art/lib64
```

扩展为：

```sh
/apex/com.android.runtime/lib64:/apex/com.android.art/lib64
```

还修复了 AFL++ 输出目录权限问题：`afl-fuzz` 是通过 `su nobody` 启动的，但首次运行时 output 目录是 root 创建的，导致 AFL++ 无法写入。修改 `fuzzing/lib/interface.py`，在创建 output 目录后执行：

```python
adb.execute_privileged_command(f"chown nobody {shell_escape(os.path.join(fuzzing_path, output_dir))}", device_id=device_id)
```

## 7. 生成 Harness

执行：

```bash
python3 harness/harness_generator.py -jo_ok -fuzz --target qb.blogfuzz
```

生成目录：

```text
target_APK/qb.blogfuzz/harnesses/Java_qb_blogfuzz_NativeHelper_fuzzMeArray@@0
```

主要文件包括：

```text
afl.js
harness.cpp
harness_debug.cpp
harness
harness_debug
info.json
seeds/
```

## 8. 设备端部署与调试验证

执行 Droidot testing setup：

```bash
python3 fuzzing/testing.py --target qb.blogfuzz --target_function 'Java_qb_blogfuzz_NativeHelper_fuzzMeArray@@0' --device 97311FFAZ004H2
```

该步骤完成：

- 在手机端编译 `harness` 与 `harness_debug`
- 上传 harness、seeds、APK、native library
- 上传 AFL++ 相关组件
- 准备 `/data/local/tmp/testing/`

随后手动执行一次 debug harness，使用 Android 10 runtime 路径：

```bash
adb -s 97311FFAZ004H2 shell "su -c 'cd /data/local/tmp/testing && LD_LIBRARY_PATH=/apex/com.android.runtime/lib64:/apex/com.android.art/lib64:.:./qb.blogfuzz/lib/arm64-v8a:/system/lib64 ANDROLIB_APP_PATH=qb.blogfuzz ANDROLIB_TARGET_LIBRARY=libblogfuzz.so ANDROLIB_CLASS0=qb/blogfuzz/NativeHelper ANDROLIB_MEMORY=memory ./harness_debug seeds/seed_generic_1 0 0'"
```

关键输出：

```text
env: 0x...
qb/blogfuzz/NativeHelperfound class: ...
alloced: ...
CALLING...
```

这说明 ART/JNI 环境、目标 class、target library 和 harness 调用链路都已基本打通。

## 9. 执行 Fuzz

短跑 60 秒验证：

```bash
python3 fuzzing/fuzz.py --target qb.blogfuzz --target_function 'Java_qb_blogfuzz_NativeHelper_fuzzMeArray@@0' --device 97311FFAZ004H2 -t 60
```

Droidot 调用链：

```text
python3 fuzzing/fuzz.py
-> fuzzing/lib/interface.py::setup_fuzz()
-> fuzzing/lib/interface.py::start_fuzz()
-> adb shell su nobody -c 'cd /data/local/tmp/fuzzing && ./fuzzing_one.sh ...'
-> /data/local/tmp/fuzzing/fuzzing_one.sh
-> /data/local/tmp/fuzzing/afl-fuzz -O -c 0 -i seeds -o output ./harness
```

AFL++ 实际命令记录在 `fuzzer_stats` 中：

```text
/data/local/tmp/fuzzing/afl-fuzz -O -c 0 -i seeds -o output_97311FFAZ004H2_10:30-07-04-2026 ./harness
```

其中：

- `afl-fuzz` 是底层 fuzz engine
- `-O` 表示 AFL++ Frida mode
- `-c 0` 表示启用 CmpLog 配置
- `seeds` 是 harness generator 生成的输入种子
- `./harness` 是 Droidot 生成的 JNI harness

## 10. Fuzz 结果

输出目录：

```text
target_APK/qb.blogfuzz/fuzzing_output/Java_qb_blogfuzz_NativeHelper_fuzzMeArray@@0/output_97311FFAZ004H2_10:30-07-04-2026
```

关键统计：

```text
run_time          : 60
fuzz_time         : 58
execs_done        : 23345
execs_per_sec     : 388.70
corpus_count      : 15
corpus_found      : 5
stability         : 100.00%
bitmap_cvg        : 0.03%
saved_crashes     : 0
saved_hangs       : 0
edges_found       : 22
total_edges       : 65536
target_mode       : shmem_testcase deferred
```

本轮结果：

```text
queue files       : 15
crashes           : 0
hangs             : 0
```

## 11. 后续复现实用命令

设备检查：

```bash
python3 - <<'PY'
import adb
print(adb.check_device('97311FFAZ004H2', check_space=True))
PY
```

生成 harness：

```bash
python3 harness/harness_generator.py -jo_ok -fuzz --target qb.blogfuzz
```

测试部署：

```bash
python3 fuzzing/testing.py --target qb.blogfuzz --target_function 'Java_qb_blogfuzz_NativeHelper_fuzzMeArray@@0' --device 97311FFAZ004H2
```

跑 60 秒：

```bash
python3 fuzzing/fuzz.py --target qb.blogfuzz --target_function 'Java_qb_blogfuzz_NativeHelper_fuzzMeArray@@0' --device 97311FFAZ004H2 -t 60
```

跑 1 小时：

```bash
python3 fuzzing/fuzz.py --target qb.blogfuzz --target_function 'Java_qb_blogfuzz_NativeHelper_fuzzMeArray@@0' --device 97311FFAZ004H2 -t 3600
```

## 12. 小结

本次尝试最终跑通了从 Pixel 4 root 环境准备，到 Droidot 设备端工具链安装，再到 APK native 入口定位、harness 生成、debug harness 验证和 AFL++ Frida mode fuzz 的完整流程。

关键阻塞点有三个：

- qdox 签名提取器在该 APK 上卡住，改为手动补 JNI 签名。
- Android 10 的 `libart.so` 路径不同于 Droidot 默认路径，补充 `/apex/com.android.runtime/lib64`。
- AFL++ 以 `nobody` 用户运行，output 目录必须 `chown nobody`，否则会启动后立即退出。

最终 60 秒 fuzz 有效执行 `23345` 次，发现 `5` 个新 corpus，未发现 crash 或 hang。
