# Package Management and Caching

This repository builds its own custom software and uses binary caches to keep deployments fast.

## Custom Packages (`pkgs/`)

The `pkgs/` directory holds custom Nix packages and derivations. These are things that are missing from upstream `nixpkgs`, or that ship there in an older version than I want.

### Automated Updates with `nvfetcher`
The custom packages are kept current with [`nvfetcher`](https://github.com/berberman/nvfetcher). The tracking targets are defined in `pkgs/nvfetcher.toml`. Running `nvfetcher` reads that file, fetches the latest upstream versions (commits, releases, tags) and writes `_sources/generated.nix` and `_sources/generated.json`. The derivation in `default.nix` then picks up the updated source with `pkgs.callPackage ../_sources/generated.nix {}`.

#### Authentication & Rate Limits
`nvfetcher` hits the GitHub API often to check for new releases, so it gets rate-limited fast. To avoid that, a GitHub personal access token is encrypted with `agenix` (`nix_access_tokens.age`).

> [!IMPORTANT]
> The `nix_access_tokens` secret is assigned to `userSecretConfig` so the standard desktop user can read it. Without that, running `nvfetcher` as a normal user fails with `403 Forbidden` errors from GitHub.

#### Updating Packages
To pull the newest sources and build them onto your system, use the custom `zsh` aliases:

*   `update`: Wraps `nvfetcher`, points it at `pkgs/nvfetcher.toml` and authenticates with your agenix keyfile (`KEYFILE_PATH=/run/agenix/nix_access_tokens`).
*   `upgrade`: Runs `update` and then `rebuild`, so it pulls new sources and redeploys the system in one command.

#### Exceptions
A couple of packages are left out of the `nvfetcher` automation on purpose. `apk-mitm` depends on a `yarn.lock` hash (`offlineCache`) that changes on every version bump, so automating it needs a custom updater script. `nuvio-desktop` is left out because the upstream developer names release artifacts inconsistently, which makes the URL hard for `nvfetcher` to template reliably.

## Binary Caches

Some packages, like custom kernels or gaming packages, are slow to compile from source. To avoid that, this configuration pulls them from several binary caches.

### Dual Configuration
Caches have to be declared in two places at once. **They must be manually kept in sync!**

1. **`flake.nix` (`nixConfig`)**: Used during the flake *evaluation* phase. Nix requires `nixConfig` to be a literal attribute set, so it cannot be imported from another file or returned by a function.
2. **`modules/system/binary-cache.nix`**: Applied to the system itself, so tools that run inside NixOS like `nixos-rebuild` know where to fetch binaries.

### Current Caches
- nix-community: Standard community binary cache.
- nix-gaming: Cache for gaming packages.
- tokidoki: Cache for `nix-gaming-edge` overrides.
- chaotic-nyx: Cache for Chaotic/CachyOS builds.
- anyrun: Cache for the Anyrun Wayland launcher.

When you add a new cache, add it to **both** files so you actually get a cache hit.
