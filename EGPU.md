# External GPU & VFIO Passthrough

This configuration runs a virtualization stack built for dynamic GPU passthrough (VFIO) on the fly.

## Dynamic Passthrough via libvirt
A custom libvirt hook script (`gpu-passthrough.nix`) binds and unbinds devices on demand. It works in four steps:
1. When the host runs normally, the eGPU stays bound to the native Linux drivers (for example `amdgpu` or `nvidia`) and can render on Linux.
2. When a Windows VM starts through `virt-manager`, the hook script unbinds the Thunderbolt-connected eGPU from the native Linux drivers and binds it to the `vfio-pci` driver.
3. The VM then boots with direct hardware access to the eGPU, so graphics performance inside the VM is close to running on bare metal.
4. When the VM shuts down, the script reverses the process. It unbinds from `vfio-pci` and binds the native Linux driver again so the host can use the card.

## Usage
Connect the Thunderbolt eGPU, launch `virt-manager` and start the VM. The libvirt hooks unload and rebind the drivers for you.
