# Build and validation

The historical [zero.sln](zero.sln) and [zero.vcxproj](zero.vcxproj) use Visual C++ and Windows Driver Kit tooling, Windows SDK 10.0.17763.0 and WindowsKernelModeDriver10.0. The project declares Debug and Release for Win32, x64, ARM and ARM64. See [README.md](README.md) for details. These project configurations are not evidence of supported or tested current Windows targets.

Use a Windows build environment with compatible SDK/WDK and toolset. Build the intended platform/configuration and record compiler/linker warnings and unavailable historical toolchains. Do not silently drop architectures or retarget as incidental cleanup.

Installation and runtime tests require appropriate administrative authorization, a driver package and signing suitable for the target Windows version. The historical install and packaging scripts require external tools/binaries and signing configuration; inspect them before use. Do not execute them on production systems or include signing credentials in changes.

Use a disposable test VM with recovery available, kernel debugger and appropriate Driver Verifier settings for runtime validation. Use bounded reads and writes to verify zero data, successful transfer counts, random-stream behavior, zero-length operations and reported length semantics. Test relevant error and unload paths, and distinguish the modern and legacy random-generator contracts. Statistical observations do not prove cryptographic suitability.

Report exact target/toolchain, signing/installation status, runtime tests and skipped coverage; compilation alone does not establish a safe or functioning driver.
