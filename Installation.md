# Installation Guide

These steps deploy this NixOS configuration to a new machine. They also work to apply it to an existing NixOS install.

## 1. Initial Setup
If you are starting from a fresh NixOS ISO, first make sure you have a working internet connection. Your disks should already be partitioned.

## 2. Clone the Repository
Clone this repository to your preferred location (e.g., `~/nix-config`):
```bash
git clone https://github.com/ang3lo-azevedo/dotfiles.git ~/nix-config
cd ~/nix-config
```

## 3. Apply the System Configuration
To apply the full system configuration (assuming the host is `pc-angelo`), run:
```bash
sudo nixos-rebuild switch --flake .#pc-angelo
```

### Standalone Home Manager
You may only want the user-level configuration, for example on a non-NixOS Linux distro. In that case use Home Manager standalone:
```bash
home-manager switch --flake .#ang3lo
```

## 4. Hardware-Specific Notes
If you are deploying this to a Samsung Galaxy Book, check the hardware modules in `modules/hardware/samsung-galaxy-book/` first. They handle:
- Fingerprint sensor compatibility.
- OmniVision Webcam Bayer decoding and rotation fixes.
- Sound configurations.
