# Gaming Setup

This configuration focuses on Linux gaming through specific kernel and software choices for high frame rates.

## Proton CachyOS
Steam uses a custom Proton build from the CachyOS team (`proton-cachyos_x86_64_v3`). Like the kernel, this Proton runtime is compiled with newer CPU instruction sets (`x86_64-v3` / AVX2) and compiler optimizations. In practice this means better performance, less stuttering and higher FPS in Windows games run through compatibility layers.

## Integration
The custom Proton versions are managed declaratively next to Steam in the configuration. Wayland-native gaming works under the Niri window manager, and `xwayland-satellite` covers X11-only legacy games.
