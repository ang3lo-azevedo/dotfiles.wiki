# Kernel Optimizations

This configuration uses the CachyOS Kernel instead of the mainline NixOS kernel for lower latency and more performance out of the hardware.

## Features
The kernel is pulled declaratively through the `nix-cachyos-kernel` flake input. The `pc-angelo` host uses the `cachyos-latest-lto-x86_64-v3` variant. This build is compiled with Link-Time Optimization (LTO) and targeted at processors that support the `x86_64-v3` architecture level, which includes the AVX2 instruction sets. The CachyOS kernel also ships advanced CPU schedulers such as BORE, tuned for desktop responsiveness.

These changes lower latency on the desktop and raise frame rates in games.
