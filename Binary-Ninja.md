# Binary Ninja

Binary Ninja is a reverse engineering platform with an API, intermediate languages (ILs) and a clean UI.

## Nix Integration

Binary Ninja is included using the `nix-binary-ninja` flake input. 

Both the personal and commercial versions need a licensed download. Because of this, the module fetches the right version and patches the ELF binaries so they run natively on NixOS.

### Features
The module patches the proprietary binaries to use the NixOS `glibc` and libraries. It sets up the Python API (the `binaryninja` python package) so you can write scripts directly. The Qt-based GUI runs under Wayland compositors like Niri.
