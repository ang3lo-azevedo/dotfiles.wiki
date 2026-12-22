# Architecture and Structure

This repository uses a modular Flake-based structure to organize both system-level NixOS configurations and user-level Home Manager configurations.

## Directory Structure
- `flake.nix` is the main entrypoint, defining inputs (like `nixpkgs`, `home-manager`, `nix-cachyos-kernel`) and outputs (the host configurations).
- `hosts/` holds host-specific configurations. For example, `pc-angelo` for the main machine.
- `modules/` is the core of the repository's modularity.
  - `system/` holds the NixOS modules (networking, bootloader, hardware quirks).
  - `home-manager/` holds the user-specific modules (Niri, Waybar, CLI tools, themes).
- `pkgs/` holds custom packages built locally from source.
- `overlays/` holds modifications to existing `nixpkgs` packages.

## Key Subsystems

### 1. Code Editors
The configuration defines a setup for **VS Code**, **Cursor** and **Antigravity IDE**. Shared settings and extensions live in `shared-settings.nix` and `shared-extensions.nix`. Extensions are fetched declaratively and symlinked to satisfy the internal IDE mechanisms (`state.vscdb`) without crashing the extension scanners.

### 2. Window Manager (Niri)
The Wayland environment relies on **Niri**, a rolling window manager. It works together with Waybar for the status bar, SwayNC for an interactive notification center and Fuzzel for the main application launcher and power menus.

### 3. Dynamic GPU Passthrough (VFIO)
A custom libvirt hook script passes the eGPU through to Windows VMs on demand. The handover is dynamic, done when a VM needs the GPU.
