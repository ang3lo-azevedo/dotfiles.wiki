# Cyber Security & Reverse Engineering

This configuration includes a set of tools for cybersecurity, reverse engineering and binary analysis, each ready to use on NixOS.

## Tools Included

| Tool | Description |
|------|-------------|
| **IDA Pro** | Disassembler and debugger, managed through `ida-pro-overlay`. |
| **Binary Ninja** | Reverse engineering platform, managed through `nix-binary-ninja`. |
| **pwndbg** | GDB plugin for exploit development and reverse engineering, with a richer debugging interface. |
| **angr-management** | GUI for the angr binary analysis framework, packaged from source with Nix. |
| **Wireshark** | Network protocol analyzer for packet inspection. |
| **MemProcFS** | PCIE DMA analysis and memory forensics, provided by the `dmatools` overlay. |
| **QRookie** | Reverse engineering and analysis tool, provided by the `glaumar_repo` NUR. |
| **registry-spy** | Inspects Windows registry files natively on Linux. |
| **dnspy** | .NET assembly editor, decompiler and debugger. |

## Nix Integration
Several of these tools, such as `angr-management`, `registry-spy` and `dnspy`, are built and packaged inside the flake's `pkgs/` directory. Because of this they run natively and reproducibly on NixOS, with no manual install scripts or isolated environments.

## Dedicated Pages
- [IDA Pro](IDA-Pro)
- [Binary Ninja](Binary-Ninja)
