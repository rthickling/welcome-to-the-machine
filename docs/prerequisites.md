# Host Prerequisites

Choose the tools for the targets you want to inspect or run. Some packages
also ship compilers or assemblers. The [contribution rules](rules.md) forbid
using them, even for a temporary check.

| Tool / Package | Purpose |
| --- | --- |
| `binutils` | Provides `objdump` and related binary-inspection tools used throughout the docs. |
| `file` | Identifies generated binaries by container and architecture. |
| `xxd` | Converts literal hex bytes to binaries and helps inspect raw output; on some distros it comes from `vim-common`. |
| `wget` | Downloads the Android command-line tools archive in the setup example below. |
| `unzip` | Extracts the Android command-line tools archive in the setup example below. |
| `qemu-user-static` | Runs committed non-x86 native targets in `experiments/poc-06-linux-arm64/`, `experiments/poc-07-riscv64/`, and `experiments/poc-09-android-elf/`. |
| `wabt` | Provides `wasm-validate` to check WebAssembly binaries without compiling them. |
| `wasmtime` | Runs the WebAssembly / WASI targets in `experiments/poc-05-wasm-wasi/`. |
| `wine64` | Lets you directly execute Windows PE binaries on Linux. |
| Android SDK / NDK binaries | Required for the APK packaging and emulator demo in `experiments/poc-10-android-apk/`. |

On Ubuntu or Debian, install the relevant packages with this command.

```bash
sudo apt install binutils file xxd wget unzip qemu-user-static wabt wine64
```

## WebAssembly

For WASI execution, unpack a prebuilt Wasmtime release for your host and
put the `wasmtime` executable on your search path. For validation alone,
use `wasm-validate` on the binary module.

## Android

For the Android APK work, the practical requirement is the official prebuilt
Android SDK / NDK package set, installed under an SDK root such as
`$HOME/android-sdk`.

```bash
mkdir -p "$HOME/android-sdk/cmdline-tools"
cd /tmp
wget https://dl.google.com/android/repository/commandlinetools-linux-14742923_latest.zip
unzip commandlinetools-linux-14742923_latest.zip
mv cmdline-tools "$HOME/android-sdk/cmdline-tools/latest"
```

Run the SDK manager from its installation directory to review the licences
and install the packages.

```bash
cd "$HOME/android-sdk/cmdline-tools/latest/bin"
./sdkmanager --licenses
./sdkmanager "platform-tools" \
           "platforms;android-35" \
           "build-tools;35.0.0" \
           "emulator" \
           "system-images;android-35;default;x86_64" \
           "ndk;27.2.12479018"
```

Those provide `adb`, `aapt` / `aapt2`, `zipalign`, `apksigner`, the Android
emulator and x86_64 system image, and binary utilities such as `llvm-objcopy`.

## Target Runtime Notes

| Target | What you need |
| --- | --- |
| Linux x86_64 command-line experiments | Normal x86_64 Linux system. |
| X11 experiments and `products/notes/targets/linux/x86_64` | Live X11 session with matching X server socket and Xauthority details. |
| WebAssembly / WASI experiments | `wasmtime`. |
| Linux ARM64, RISC-V, Android-style ELF experiments | `qemu-user-static`. |
| Windows PE experiments and product targets | Windows loader, typically `wine64` on Linux. |
| Android APK experiments and product targets | Android SDK / NDK binaries above, plus either the Android emulator or a real `adb`-connected device. |
| Apple runtime execution | Not yet demonstrated; current Apple verification is structural on Linux only. |

The committed binaries are ready to run on their respective targets.
No compilation or assembly step is required.
