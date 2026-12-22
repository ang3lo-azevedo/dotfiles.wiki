# Hardware & Hardware Fixes

Hardware support, mostly for the Samsung Galaxy Book 5 Pro / Book 4, needs specific NixOS modules to work around the laptop's quirks. These live in the `modules/hardware/samsung-galaxy-book/` directory.

## Fingerprint Sensor
The sensor is handled by `fprintd` with a custom `libfprint` overlay. The overlay pulls a newer source, patches the `egismoc` driver to add support for the `1c7a:05a5` sensor device and turns on PAM authentication across the system (`login`, `sudo`, `swaylock` and so on).

## Audio & Webcam
Custom NixOS modules set up the ALSA/Pipewire routing for the speakers. The Intel MIPI camera runs through a dedicated libcamera stack:
- Custom tuning files (`ov02c10.yaml` / `ov02e10.yaml`) go into the libcamera software ISP to fix color balancing and purple tints.
- A custom `bayer-fix-v0.7.patch` applies a 180-degree rotation inside libcamera so the Bayer grid decodes correctly on cameras mounted upside down.
- A background `camera-relay` service bridges libcamera to a `v4l2loopback` device named "Built-in Front Camera" so applications can use the camera.

## Keyboard & Function Keys
The `keyd` daemon maps the `samsung-galaxybook` hardware keys. A custom script (`kbdillumtoggle.sh`) toggles the keyboard backlight by writing to the device hardware file directly.

## Build Workarounds
Temporary Nixpkgs overlays disable failing tests and parallel builds for packages like `sdl3` and `ibus` so the system builds reliably on this hardware.
