# Droidot Fuzz Log 1

## Basic Info

- Date: 2026-04-07 10:38:03 CST
- Host working directory: `/home/tsn/fuzz/droidot`
- Device: Pixel 4
- Device serial: `97311FFAZ004H2`
- Android version: 10
- ABI: `arm64-v8a`
- Root status: Magisk root available, `uid=0(root)`

## Target APK

- Source APK: `qb.blogfuzz.apk`
- Droidot target name: `qb.blogfuzz`
- Droidot APK path: `target_APK/qb.blogfuzz/base.apk`
- Package name: `qb.blogfuzz`
- App name: `BlogFuzz`
- Native library: `lib/arm64-v8a/libblogfuzz.so`

## Target JNI Function

- Selected JNI entry: `Java_qb_blogfuzz_NativeHelper_fuzzMeArray`
- Java declaration: `public native void fuzzMeArray(byte[] bArr);`
- Signature file: `target_APK/qb.blogfuzz/signatures_pattern.txt`
- Signature entry:

```text
Java_qb_blogfuzz_NativeHelper_fuzzMeArray void:byte[]
```

- Offset file: `target_APK/qb.blogfuzz/signatures_libraries_offsets.txt`
- Offset entry:

```text
Java_qb_blogfuzz_NativeHelper_fuzzMeArray void:byte[] libblogfuzz.so 2576
```

## Setup Notes

- Installed Droidot's Termux toolchain bundle to `/data/data/com.termux` on the Pixel 4.
- Verified Droidot device check:

```text
adb.check_device('97311FFAZ004H2', check_space=True) == OK
```

- Installed host-side Python dependency `androguard`.
- Used `jadx 1.4.7` from `/tmp/jadx/bin/jadx`, because `jadx 1.5.2` failed under the host Java 8 runtime.

## Issues Encountered

- The project's qdox native signature extractor hung while processing this APK, so the `fuzzMeArray(byte[])` JNI signature was added manually.
- `static_analysis/JNIOffset/findJNIOffsets.sh` did not work on this Pixel 4 Android 10 image because it hardcoded `/apex/com.android.art/lib64`; Android 10 has `libart.so` at `/apex/com.android.runtime/lib64`.
- Since `libblogfuzz.so` exports the JNI symbol directly, the function offset was taken from `readelf`/`nm`: `0x0a10`, decimal `2576`.
- The initial fuzz run produced an empty output directory because AFL++ ran as `nobody`, but the output directory was owned by `root:root`. Fixed by chowning the output directory to `nobody`.

## Local Code Adjustments

- `fuzzing/fuzzing_one.sh`: added `/apex/com.android.runtime/lib64` to `LD_LIBRARY_PATH` for Android 10 compatibility.
- `fuzzing/lib/interface.py`: added `chown nobody` for each fuzz output directory after creation.

## Harness Generation

Command:

```bash
python3 harness/harness_generator.py -jo_ok -fuzz --target qb.blogfuzz
```

Generated harness:

```text
target_APK/qb.blogfuzz/harnesses/Java_qb_blogfuzz_NativeHelper_fuzzMeArray@@0
```

Testing/setup command:

```bash
python3 fuzzing/testing.py --target qb.blogfuzz --target_function 'Java_qb_blogfuzz_NativeHelper_fuzzMeArray@@0' --device 97311FFAZ004H2
```

Manual seed execution succeeded and reached:

```text
CALLING...
```

## Fuzz Command

Command:

```bash
python3 fuzzing/fuzz.py --target qb.blogfuzz --target_function 'Java_qb_blogfuzz_NativeHelper_fuzzMeArray@@0' --device 97311FFAZ004H2 -t 60
```

Underlying AFL++ command from `fuzzer_stats`:

```text
/data/local/tmp/fuzzing/afl-fuzz -O -c 0 -i seeds -o output_97311FFAZ004H2_10:30-07-04-2026 ./harness
```

- Fuzzer: AFL++ `++4.32c`
- Mode: Frida mode via `-O`
- Target binary: Droidot-generated `./harness`

## Fuzz Output

Output directory:

```text
target_APK/qb.blogfuzz/fuzzing_output/Java_qb_blogfuzz_NativeHelper_fuzzMeArray@@0/output_97311FFAZ004H2_10:30-07-04-2026
```

Key stats:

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

Corpus/crashes:

```text
queue files       : 15
crashes           : 0
hangs             : 0
```

## Next Command

To run a longer campaign:

```bash
python3 fuzzing/fuzz.py --target qb.blogfuzz --target_function 'Java_qb_blogfuzz_NativeHelper_fuzzMeArray@@0' --device 97311FFAZ004H2 -t 3600
```
