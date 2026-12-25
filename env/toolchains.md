# Build toolchains

Build [Pavo on each phone](adeb.md#build-the-scheduler) in ARM64 Debian/ADEB
with LLVM 19.1.7 and Rust 1.88.0.

## Pixel 6 tools

| Static AArch64 executable | Compiler used for the Pixel 6 build |
|---|---|
| [stress-ng 0.18.07](../workloads/README.md#stress-ng) | Ubuntu GCC 13.3.0 |
| [uclamp_floor_daemon](../baselines/README.md#uclamp-gfx) | Debian GCC 12.2.0 |
| [sysmon_native](../experiments/pixel6/README.md#temperature-experiment) | GCC in ADEB |

## Cross-compiling for ARM64

You can also build all three tools on an x86-64 Ubuntu 24.04 host.
Install the GNU AArch64 cross-compilers and development libraries:

```sh
sudo apt-get update
sudo apt-get install build-essential git gcc-aarch64-linux-gnu g++-aarch64-linux-gnu libc6-dev-arm64-cross
```

For [stress-ng 0.18.07](../workloads/README.md#stress-ng), use the static
build with `aarch64-linux-gnu-gcc` and `aarch64-linux-gnu-g++`.
Build the UCLAMP daemon and temperature sampler from the Pavo repository root:

```sh
aarch64-linux-gnu-gcc -static -O2 -Wall -Wextra \
  baselines/uclamp_gfx/uclamp_floor_daemon.c -o uclamp_floor_daemon
aarch64-linux-gnu-gcc -static -O2 -Wall -Wextra \
  experiments/pixel6/sysmon_native.c -o sysmon_native
```

## Windows alternative for the temperature sampler

Set `ANDROID_NDK_HOME` to Android NDK r27 (`27.0.12077973`). From the
repository root in PowerShell, build `sysmon_native` for ARM64 and Android API 30:

```powershell
$cc = "$env:ANDROID_NDK_HOME\toolchains\llvm\prebuilt\windows-x86_64\bin\aarch64-linux-android30-clang.cmd"
& $cc -O2 -Wall -o sysmon_native experiments/pixel6/sysmon_native.c
```
