# Architecture

See [README.md](README.md) for user-facing device paths and examples.

[zero.cpp](zero.cpp) contains the kernel driver implementation. It exposes two character devices (native Zero and Random, with corresponding Win32 paths). Reads generate the requested stream data without a backing file or disk; writes discard the supplied bytes. A reported file length of zero does not mean end-of-stream. Applications should request bounded reads.

Random generation depends on the compile-time target. The Vista-and-later path calls SystemPrng through ksecdd.lib; older-target builds use RtlRandomEx/RtlRandom with a driver-load-time seed. The latter is not suitable for cryptography. Preserve the distinction rather than assuming runtime detection or replacing the random source without reviewing its kernel-mode contract.

[zero.vcxproj](zero.vcxproj) and [zero.sln](zero.sln) define the Visual C++/WDK build. Legacy build files and INF variants are retained in the tree. [install.cmd](install.cmd) installs/starts the service using staged binaries; [mkcab.cmd](mkcab.cmd) contains the historical catalog/CAB packaging and signing flow. Neither script is a self-contained current driver distribution. Keep packaging and installation separate from the driver implementation.
