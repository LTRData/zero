# Contributing

Read [README.md](README.md), [ARCHITECTURE.md](ARCHITECTURE.md) and [BUILD.md](BUILD.md). Provide a focused reproducer with the target Windows version, architecture, toolchain, device path, operation and expected/observed status and transfer count.

Preserve device names, stream behavior, kernel-mode buffer and request semantics, and compile-time random-source distinctions. Review kernel resource lifetime, IRQL and error paths when modifying dispatch or initialization. Keep compatibility and packaging changes separate from unrelated source fixes.

Follow existing C++ style, document public/device contract changes and avoid new warnings. Perform runtime tests only in an explicitly authorized disposable test environment; report actual build, driver signing and runtime validation. Preserve the [MIT license](LICENSE) and original attribution. Do not include signing credentials or publish driver binaries as incidental validation.
