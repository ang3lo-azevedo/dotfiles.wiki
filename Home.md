# NixOS Configuration

Personal NixOS configuration for `pc-angelo` (desktop / Samsung Galaxy Book laptop), managed with flakes and Home Manager.


## Flake Inputs
| Input | Purpose |
|---|---|
| `nixpkgs` | nixos-unstable, primary package set |
| `home-manager` | User environment management |
| `agenix` | Secret management (age-encrypted secrets) |
| `disko` | Declarative disk partitioning |
| `stylix` | System-wide theming |
| `lanzaboote` | Secure Boot support |
| `impermanence` | Opt-in persistence on ephemeral root |
| `nix-cachyos-kernel` | CachyOS-patched kernel builds |
| `nix-gaming` | wine-cachyos and gaming-related packages |
| `chaotic` | Chaotic-AUR Nyx overlay (nordvpn, etc.) |
| `zen-browser` | Zen Browser flake |
| `nixcord` | Discord client configuration via Home Manager |
| `spicetify-nix` | Spotify customisation |
| `pwndbg` | Pwndbg GDB extension |
| `ida-pro-overlay` | IDA Pro packaging |
| `binaryninja` | Binary Ninja packaging |
| `proxmox-nixos` | Proxmox VE NixOS modules and overlay |
| `dmatools` | MemProcFS / DMA tooling |
| `cpak` | Rootless per-app sandbox runtime, used for the upstream Bottles build |
| `pre-commit-hooks` | Nix-managed pre-commit hooks |
| `xddxdd-nur` | bambu-studio-bin and other NUR packages |
| `nixpkgs-xr` | OpenXR / VR packages for NixOS |
| `antigravity-nix` | Google Antigravity tool packaging |
| `antigravity-filter-bypass` | Antigravity safety-filter Stop hook plugin (non-flake src) |
| `nixvirt` | Declarative libvirt domains |
| `samsung-galaxy-book-linux-fixes` | Kernel/module fixes for Samsung Galaxy Book (non-flake src) |
| `libfprint-src` | libfprint fork with EgisTec SDCP fingerprint support (non-flake src) |
| `firefox-addons` | Firefox add-on packages for Home Manager |
| `berberman` | berberman's flakes, provides apple-color-emoji |
| `nirinit` | nirinit Niri window manager init helper |
| `pear-desktop` | Pear Desktop (formerly youtube-music) electron app |
| `sonata` | Sonata multi-source music player (Tauri GUI and terminal client) |
| `affinity-nix` | Affinity Designer/Photo/Publisher NixOS modules |
| `mpv-config` | Personal mpv configuration (non-flake src) |
| `trakt-scrobbler-src` | Trakt scrobbler source used for local package (non-flake src) |
| `angr-management` | angr-management source for local package build (non-flake src) |
| `photogimp` | PhotoGIMP assets and config (non-flake src) |
| `ist-fenix-auto-enroller` | IST Fénix course enrollment automation tool |
| `steam-config-nix` | Steam launch options and compatibility tool management |
| `glaumar_repo` | glaumar's NUR, provides QRookie |
| `stremio-enhanced` | Enhanced Stremio desktop client source (non-flake src) |
| `custom-packages` | Custom package flake, provides Playtorrio v2 |
| `nix-vscode-extensions` | VS Code / Cursor extension packages |

## Flake Helpers
Two Nix helper functions are defined at the top of `flake.nix` outputs to keep host definitions concise.

**`mkNixosSystem { system, modules, specialArgs }`**
Thin wrapper around `nixpkgs.lib.nixosSystem` that forwards `system`, `modules`, and `specialArgs` verbatim.

**`mkHostConfig { stdenv, hostname, modules ? [] }`**
Builds a complete host configuration attribute set consumed by `mkNixosSystem`. It automatically:
- Sets `networking.hostName` to `hostname`.
- Includes `hosts/<hostname>/disko.nix` and the disko NixOS module when the file exists.
- Includes `hosts/<hostname>/configuration.nix`.
- Wires in the agenix NixOS module.
- Merges any extra `modules` passed by the caller (Home Manager, stylix, lanzaboote, chaotic, overlays, etc.).

Current outputs: `nixosConfigurations.pc-angelo`, `nixosConfigurations.server-angelo`, and a standalone `homeConfigurations."ang3lo"`.

## Hosts

### `pc-angelo-win`
- _Windows host managed via Ansible (bootstrap.ps1 + playbook.yml), no NixOS configuration._

### `pc-angelo`
- Configuration: `hosts/pc-angelo/configuration.nix`
- Disk layout: `hosts/pc-angelo/disko.nix`
- Hardware profile: `hosts/pc-angelo/hardware/galaxybook5`

### `proxmox-vm`
- Configuration: `hosts/proxmox-vm/configuration.nix`
- Hardware: `hosts/proxmox-vm/hardware-configuration.nix`

## Custom Packages

Packages defined locally in `pkgs/`, not available in nixpkgs:

- `ang3lo-nur`
- `samsung-galaxy-book-linux-fixes`
- `th3m1ghtyduck-nur`

## Overlays

Nixpkgs overlays live in `overlays/` and are applied through the shared
`sharedOverlays` list in `flake.nix`, which feeds both the NixOS package set and
the standalone Home Manager configuration.

- `overlays/android-studio-local-build.nix`, Unpack locally instead of uploading the archive to remote builders
- `overlays/angr.nix`, angr overlay
- `overlays/appimage-local-build.nix`, Unpack AppImages locally instead of uploading them to remote builders
- `overlays/build-fixes.nix`, Temporary build fixes for nixpkgs packages until they land upstream
- `overlays/firefox-addons.nix`, firefox-addons overlay
- `overlays/local-builds.nix`, Binary extractions and light wrappers: cheaper to build locally than to upload
- `overlays/python-packages.nix`, python-packages overlay

## System Modules

### display-manager
**Enabled services / programs:**
- `niri`

### gaming

**Packages:**
- ``
- `proton-ge-bin`
- `proton-linuwux`
- `steamtinkerlaunch`

### networking

**Packages:**
- ``
- `coreutils`
- `gawk`
- `iproute2`
- `networkmanager`
- `systemd`

### services
**Enabled services / programs:**
- `mullvad-vpn`
- `nordvpn`
- `openlogi`

**Packages:**
- ``
- `xdg-desktop-portal-gnome`
- `xdg-desktop-portal-gtk`
- `xdg-desktop-portal-termfilechooser`

### utilities

**Packages:**
- ``
- `age`
- `age-plugin-yubikey`
- `btop`
- `gh`
- `git`
- `gparted`
- `ntfs3g`
- `pcsc-tools`
- `pcsclite`
- `ragenix`
- `vim`
- `wget`
- `yubikey-manager`
- `zsh`

### virtualization
**Enabled services / programs:**
- `virt-manager`

**Packages:**
- ``
- `dnsmasq`
- `pciutils`
- `podman-compose`
- `virtiofsd`

### cyber

**Packages:**
- ``
- `dirbWordlists`
- `nmap`
- `rockyou`
- `seclists`
- `wfuzz`

### dev

**Packages:**
- ``
- `arduino-ide`

### Core
- `openssh`
- `nix-ld`

## Home Manager Modules

### utilities
**Enabled services / programs:**
- `vdirsyncer`

**Packages:**
- ``
- `adwaita-icon-theme`
- `betterbird`
- `bitwarden-desktop`
- `brightnessctl`
- `cachix`
- `dust`
- `fastfetch`
- `hyprfm`
- `jq`
- `libreoffice-qt`
- `nautilus`
- `networkmanagerapplet`
- `nvfetcher`
- `nwg-displays`
- `openvpn`
- `pre-commit`
- `pwvucontrol`
- `qpwgraph`
- `restic-browser`
- `scrcpy`
- `sqlitebrowser`
- `universal-android-debloater`
- `wlr-randr`
- `zapzap`

### window-manager
**Enabled services / programs:**
- `fuzzel`
- `hyprlock`
- `swayidle`
- `swaync`

**Packages:**
- ``
- `bemoji`
- `bzmenu`
- `cliphist`
- `curl`
- `grim`
- `iwmenu`
- `jq`
- `lswt`
- `niri`
- `playerctl`
- `pwmenu`
- `slurp`
- `swaybg`
- `wl-clipboard`
- `wl-mirror`
- `wtype`
- `xwayland-satellite`

### media
**Enabled services / programs:**
- `obs-studio`

**Packages:**
- ``
- `blender`
- `gimp`
- `inform7`
- `inkscape`
- `kdePackages.kdenlive`
- `spotube`
- `stremio-enhanced`
- `stremio-linux-shell`

### gaming

**Packages:**
- ``
- `cemu`
- `faugus-launcher`
- `lutris`
- `monkeylauncher`
- `owmods-gui`
- `prismlauncher`
- `protonup-qt`
- `steamidra`
- `umu-launcher`
- `xr.wayvr`

### cyber

**Packages:**
- ``
- `aleapp`
- `analyzeMFT`
- `apk-mitm`
- `apktool`
- `arjun`
- `avml`
- `batch-leapp`
- `bettercap`
- `binwalk`
- `bkcrack`
- `bloodhound-quickwin`
- `burpsuite`
- `caido-cli`
- `caido-desktop`
- `capa`
- `certipy`
- `chainsaw`
- `chisel`
- `ciphey`
- `cleapp`
- `coercer`
- `commix`
- `ctf-dl`
- `ctfd-parser`
- `dalfox`
- `detect-it-easy`
- `dirbWordlists`
- `dislocker`
- `dleapp`
- `dwarf2json`
- `elfutils`
- `enum4linux-ng`
- `ese-database-view`
- `evil-winrm`
- `evolve`
- `evtx`
- `exiftool`
- `feroxbuster`
- `ffmpeg`
- `ffuf`
- `file`
- `flask-unsign`
- `ghidra`
- `git-dumper`
- `gleapp`
- `gobuster`
- `haiti`
- `hashcat`
- `hashid`
- `hayabusa-sec`
- `hindsight`
- `httpx`
- `ida-pro`
- `ileapp`
- `imhex`
- `jadx`
- `john`
- `katana`
- `kerbrute`
- `lava`
- `libesedb`
- `libewf`
- `libfsntfs`
- `libguestfs-with-appliance`
- `libpff`
- `libscca`
- `ligolo-ng`
- `lleapp`
- `metasploit`
- `mimikatz`
- `mitm6`
- `naabu`
- `netexec`
- `nmap`
- `nuclei`
- `one_gadget`
- `openldap`
- `outguess`
- `patchelf`
- `pdf-parser`
- `pdfcrack`
- `pdfid`
- `pngcheck`
- `poppler`
- `pspy`
- `pwninit`
- `python3Packages.ropper`
- `raccoon-scanner`
- `radare2`
- `recon-ng`
- `registry-spy`
- `regripper`
- `responder`
- `rleapp`
- `rockyou`
- `rsactftool`
- `rusthound-ce`
- `sage`
- `scalpel`
- `seclists`
- `sidr`
- `sleuthkit`
- `smbmap`
- `so-crates`
- `sonic-visualiser`
- `sqlmap`
- `sstv`
- `steghide`
- `stegseek`
- `stegsolve`
- `subfinder`
- `sysmontools`
- `testdisk`
- `theharvester`
- `tplmap`
- `trufflehog`
- `unzip`
- `visidata`
- `vleapp`
- `volatility-toolkit`
- `volatility2-bin`
- `wafw00f`
- `wfuzz`
- `whatweb`
- `xsstrike`
- `yara`
- `zeek`
- `zsteg`

### dev
**Enabled services / programs:**
- `uv`

**Packages:**
- ``
- `android-studio`
- `android-tools`
- `cargo`
- `cmake`
- `code-cursor`
- `gcc`
- `glew`
- `glfw`
- `glm`
- `gnumake`
- `go`
- `gopls`
- `intellij-idea`
- `jdk21`
- `just`
- `lazygit`
- `libGL`
- `ltex-ls-plus`
- `nil`
- `nix-output-monitor`
- `nix-tree`
- `nixfmt`
- `nodejs`
- `nvd`
- `pkg-config`
- `powershell`
- `processing`
- `python3Packages.pip`
- `resurrect`
- `semgrep`
- `sensible`
- `texliveFull`
- `tinymist`
- `typst`
- `vim-tmux-navigator`
- `websocat`
- `yank`

### theming

**Packages:**
- ``
- `papirus-icon-theme`

## Hardware Modules

Reusable hardware modules live in `modules/hardware/` and are imported by host configurations.

- `modules/hardware/amdgpu.nix`
- `modules/hardware/bluetooth.nix`
- `modules/hardware/egpu-rebar.nix`
- `modules/hardware/fwupd.nix`
- `modules/hardware/intelgpu.nix`
- `modules/hardware/mesa-git.nix`
- `modules/hardware/thunderbolt.nix`

### `samsung-galaxy-book`
- `modules/hardware/samsung-galaxy-book/audio.nix`
- `modules/hardware/samsung-galaxy-book/default.nix`
- `modules/hardware/samsung-galaxy-book/display-brightness.nix`
- `modules/hardware/samsung-galaxy-book/egpu-disconnect.nix`
- `modules/hardware/samsung-galaxy-book/egpu-mouse-fix.nix`
- `modules/hardware/samsung-galaxy-book/egpu-usb-audio-fix.nix`
- `modules/hardware/samsung-galaxy-book/fingerprint.nix`
- `modules/hardware/samsung-galaxy-book/fn-keys/default.nix`
- `modules/hardware/samsung-galaxy-book/fn-keys/keyd.nix`
- `modules/hardware/samsung-galaxy-book/gaze.nix`
- `modules/hardware/samsung-galaxy-book/resume-pl1-fix.nix`
- `modules/hardware/samsung-galaxy-book/touch-to-pointer.nix`
- `modules/hardware/samsung-galaxy-book/usbc-video-fix.nix`
- `modules/hardware/samsung-galaxy-book/webcam.nix`

  **Enabled services / programs:**
  - `fprintd`

---
_Generated automatically by `scripts/generate-wiki.sh`, do not edit manually._
