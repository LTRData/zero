# zero agent instructions

Read [README.md](README.md), [ARCHITECTURE.md](ARCHITECTURE.md), [BUILD.md](BUILD.md) and [CONTRIBUTING.md).

- This is a Windows kernel driver exposing zero-filled and random byte streams as character devices, not a disk-erasure tool, filesystem or virtual disk. Preserve the device names, bounded-read and discard-write semantics, and reported length behavior.
- Keep kernel-mode dispatch, request completion, buffer handling, IRQL constraints and cleanup correct. Review status and transferred-byte counts for error and zero-length cases. Do not introduce user-mode APIs into kernel code.
- Preserve the distinction between the modern SystemPrng path and the older-target non-cryptographic RtlRandomEx/RtlRandom fallback. Selection is compile-time; do not imply that all builds provide cryptographic randomness.
- Preserve architecture-specific and legacy build paths unless deliberately changing compatibility. Historical WDK project, INF, install and signing files do not establish current OS or signature support.
- Never install, load or modify a driver on a production host for routine tests. Use an authorized disposable Windows VM, appropriate signed/test-signed binaries, kernel debugging and Driver Verifier as applicable. Report actual build, installation and runtime coverage separately.
- Follow existing C++ style, document contract changes, avoid new compiler warnings and preserve MIT attribution. Do not change versions, publishing, signing keys or driver installation policy incidentally.
