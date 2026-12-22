# IDA Pro

IDA Pro is an interactive disassembler and debugger, widely used for software reverse engineering.

## Nix Integration

IDA Pro comes in through the `ida-pro-overlay` flake input. 

The overlay lets you declaratively configure and install your licensed copy of IDA Pro into the Nix store. 

### Features
The overlay can download the installer, if it is hosted privately, or wrap a local installation. It also links the dependencies IDA Pro needs, such as Python 3, PyQt5 and the Hex-Rays decompilers, so they are available in the NixOS environment. This avoids the usual "missing shared library" errors on Linux.
