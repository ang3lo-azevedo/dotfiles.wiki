# Local AI

Everything runs on this machine: models in llama.cpp behind llama-swap, a chat UI in open-webui, web search through a private SearXNG and editor clients pointed at the same llama-swap. Nothing is sent to a cloud model.

## Layout

| Piece | Where | Address |
|---|---|---|
| llama-swap + llama.cpp (Vulkan build) | `modules/system/services/llama-cpp.nix` | `http://127.0.0.1:8081/v1` (OpenAI API) |
| open-webui | `modules/system/services/llama-cpp.nix` | `http://127.0.0.1:8080` |
| SearXNG (search backend) | `modules/system/services/searxng.nix` | `127.0.0.1:29483` |
| Zed agent | `modules/home-manager/dev/code-editors/zed.nix` | |
| opencode | `modules/home-manager/dev/code-editors/opencode.nix` | |
| aider | `modules/home-manager/dev/code-editors/aider.nix` | |
| Zen search keywords | `modules/home-manager/browsers/zen-browser/search.nix` | |

## Models

| Model id | Build | Role | Lives on |
|---|---|---|---|
| `qwen4-35b-a3b` | OS-Software Qwen4 35B-A3B Heretic v3, Unsloth UD-Q3_K_XL | default when docked: chat, research, writing and coding | external disk |
| `minicpm5-15b-a2.5b` | SC117 MiniCPM5 15B-A2.5B abliterated, FIT-Q4_K_M | undocked fallback (iGPU) | internal disk (symlinked on the external) |

Qwen4 35B-A3B is a Mixture of Experts: 35B parameters in the experts, about 3B active per token, plus a 20.5B per-layer embedding table (PLE) in the second GGUF file. The PLE is a lookup table that reads only a few MB per answer, so it stays in system RAM at almost no cost. It is Unsloth's Q8_0 table rather than the IQ4_NL one the builds ship with: Unsloth measured ~6% lower KLD. Since the table is never in VRAM and only a few rows are read per token, the bigger file costs disk space and nothing else.

The abliterated builds have the refusal behaviour removed, which matters for security work. Heretic v3 took refusals from 206/208 to 2/208 (0/47 with thinking on) with MMLU unchanged (81.58% to 81.51%). It edits 44 dense tensors and leaves the routed experts and the MTP head bit-identical. It replaced SC117's abliteration, which still refused 10% of prompts. Its embedded chat templates were checked for injected commands before use: one "uncensored" Qwen4 upload on Hugging Face hid a shell injection there.

Both GGUFs carry their own chat template, so tool calls parse without pinning one.

Context windows: 128k for `qwen4-35b-a3b` and 128k for MiniCPM5. Each client declares the same numbers.

### Why MiniCPM5 undocked

Undocked there is no eGPU and no external disk, so the model has to fit the internal disk and run on the Lunar Lake iGPU out of shared RAM. MiniCPM5 is a Mixture of Experts with 2.5B parameters active per token, so each token reads about a third of what a dense 8B does. OpenBMB ranks it first among models under 20B and above Qwen3.6-35B-A3B overall. SC117's FIT abliteration measured 0.5% refusals with KLD 0.016.

Measured on the iGPU (`--device Vulkan0`, 32k context, b13264, the 8B was never re-run on b13590):

| Model | Generation (prose / code) | Reading a 15k prompt |
|---|---|---|
| MiniCPM5 15B-A2.5B FIT-Q4_K_M | 29 / 29 tok/s | 87 tok/s (313 on b13590) |
| Qwen3 8B q4_K_M (before) | 16 / 17 tok/s | 69 tok/s |

Qwen4 35B-A3B does not fit undocked: even its 2-bit build plus the PLE is ~24.5 GB.

### Why Qwen4 35B-A3B

Qwen's own comparison puts it ahead of Qwen3.8-27B (dense) and Inkling2 Mini on coding, agent and professional benchmarks, with Qwen3.8-27B only ahead on GPQA (89.2 vs 86.9). Qwen3.8-Flash-Next beats it on some tests but is 180B. NVIDIA's Nemotron Cascade 3 30B-A3B ties it on agentic coding and is weaker on general knowledge.

### Why two builds

Quality from SC117's perplexity measurements of the same quant types (lower is better). Speed was measured on this machine with MTP on and nothing else using the CPU, at 32k context on b13264 (see the VRAM budget for the configured contexts on b13590):

| Build | General text | Code | Generation (prose / code) | Reading a 16k prompt | VRAM |
|---|---|---|---|---|---|
| UD-Q3_K_XL (`qwen4-35b-a3b`) | **4.918** | 3.669 | 39 / 47 tok/s | 576 tok/s | ~4 GB of experts on the CPU |
| GSQ-RCO IQ3_XXS (`qwen4-35b-a3b-coder`) | 5.078 | **3.617** | 68 / 96 tok/s | ~1300 tok/s | fits whole |
| UD-IQ2_XS (not kept) | 4.945 | | 71 / 91 tok/s | 1284 tok/s | fits whole |
| Qwen3 30B-A3B q4 (before) | | | 43 / 42 tok/s | 617 tok/s | partly |

UD-Q3_K_XL is the better writer, IQ3_XXS the better coder and twice as fast. Because IQ3_XXS runs entirely on the GPU, CPU load from other apps does not slow it down. UD-Q3_K_XL drops to ~20 tok/s while something like mpv keeps a core busy, since its CPU-side experts wait on the slowest of the 4 threads.

Speculative decoding with Qwen4's built-in MTP head never changes the answers, because the full model verifies every drafted token. Two drafted tokens suit the prose model (more of them get rejected in prose), three the coder.

### Earlier measurements

Qwen3 30B-A3B q4 under llama.cpp, while tuning (14k-token prompt, 32k context):

| Setting | Generation | Reading a 14k-token prompt |
|---|---|---|
| defaults (`--fit`, 2 threads, 512-token batches) | ~32 tok/s | 60 s |
| 2048-token batches | ~30 tok/s | 26 s |
| 2048-token batches, 4 threads | ~39 tok/s | 25 s |
| same, split across eGPU and iGPU | ~37 tok/s, 14 tok/s after the long prompt | 99 s |

The iGPU has no memory of its own, so splitting onto it only adds a slow stage to every token.

Muse Glimmer 1.5 30B (dense) was tried under ollama at ~19 tok/s and always reasoned for over a thousand tokens, so it was not kept.

Tried again on b13590 (2026-12-22) against the Heretic v3 coder, same 96k context, with security and NixOS prompts:

| | Glimmer 1.5 30B (AtomicChat uncensored, RCO IQ3_S + DFlash-2) | Qwen4 Heretic v3 IQ3_XXS |
|---|---|---|
| Generation | 21 to 29 tok/s (the drafter accepted ~10%) | 56 to 71 tok/s |
| Refusals on 4 security prompts | none | none |
| Finished all 4 within 8k tokens | no: reasoned through the whole budget on the nmap triage | yes |
| NixOS sshd + fail2ban module | short, but uses options that do not exist (`AuthMethods`, `bantimeArith`) | evaluates, but puts the cipher lists in `extraConfig` with backslash line breaks that sshd does not support |

Its coding benchmark lead did not show on these tasks and it is 2.5x slower, so Qwen4 stays.

Inkling 2 Mini (SC117 FIT IQ3_XXS, 11.5 GB) on the iGPU: 15 to 16 tok/s and 157 tok/s prompt reading, against 28 and 313 for MiniCPM5, so MiniCPM5 stays.

## VRAM budget (16 GB)

- q8_0 KV cache for every model. Context against speed on b13264, same prompts (b13590 is 10 to 25% faster, see below):

| Build | 32k | 64k | 96k | 128k |
|---|---|---|---|---|
| `qwen4-35b-a3b` (prose / long prompt read) | 45 tok/s | 39 / 576 tok/s | 33 / 448 tok/s | **30 / 392 tok/s** |
| `qwen4-35b-a3b-coder` (code / long prompt read) | 81 tok/s | 72 / ~1300 tok/s, fits whole | **68 / 608 tok/s** | 55 tok/s |

  The prose model is already partly on the CPU, so going to 128k costs it ~20%. The coder fits the GPU whole up to 64k. At 96k some experts spill to the CPU, which barely changes generation but halves prompt reading. 128k slows generation too.
- `--fit` (on by default) moves expert weights to system RAM until the rest fits in VRAM. Pinning tensors with `-ot` switches `--fit` off in this llama.cpp build. The model then overflows VRAM and the GPU resets.
- The prose model uses 2048-token batches: long prompts copy its CPU-side experts over Thunderbolt once per batch. The coder uses 512-token micro-batches so the MTP context still fits beside it.
- `--threads 4`: the default picked 2 for the CPU-side experts. 8 is no faster than the 4 P-cores.
- `qwen4-35b-a3b` passes `--spec-draft-n-ubatch 512` so the MTP draft context uses a smaller physical batch beside compositor buffers on the eGPU and shrinks draft prefill submissions.
- `llama-serve.sh` passes `--device` for the card named "RX 9060 XT". Vulkan numbers devices in enumeration order, which shifts with the dock. Without `--device` llama.cpp would also split the model onto the iGPU.
- llama-swap runs one model at a time. Switching models reloads from disk.
- llama.cpp is overridden to b13590 (nixpkgs is at b12977, where the MTP head never engages). From b13265 the Vulkan backend compiles shaders at runtime with a bundled shaderc that CMake would download. The override pins the four archives from `ggml/src/ggml-vulkan/cmake/shaderc/sources.json` and passes them with `GGML_VULKAN_SHADERC_SOURCE_DIR`, like upstream's `.devops/nix/package.nix`. Bumping the tag means copying the new hashes from that file.
- b13590 against b13264, same files and flags: the prose model went from 30 to 34 tok/s at 128k (prompt reading 392 to 503), the coder at 96k from 68 to 75 tok/s on code (608 to 720) and MiniCPM5 on the iGPU reads prompts at 313 tok/s instead of 87.
- llama-server rejects a request bigger than the context instead of truncating it. Every client declares the window so it compacts or trims before hitting it.

## Docked and undocked

The big models live on the external Thunderbolt NVMe. `llm-reconcile` (`llama-cpp/scripts/reconcile.sh`) runs at boot and on every eGPU or disk hotplug (udev):

1. eGPU present: open-webui defaults to `qwen4-35b-a3b`, otherwise to MiniCPM5.
2. External disk present: `/var/lib/llm-models/active` is bind-mounted to `/mnt/external/llm`, otherwise to the small internal fallback store. llama-swap is restarted so its private mount namespace sees the swap.
3. If `DEFAULT_MODELS` changed and `open-webui.service` is already active, `llm-reconcile` waits up to 60 s for `http://127.0.0.1:8080/health` before running `try-restart`. If `/health` never answers, it skips the restart so a dock hotplug during startup cannot stop an Alembic SQLite migration halfway through.

llama-swap always reads the same path, so its config never changes when the dock comes and goes. New models are downloaded by hand into the store. llama-swap runs as a systemd DynamicUser, so the files only need to be world-readable.

## open-webui

- No login (`WEBUI_AUTH=False`), telemetry off. The only connection is llama-swap through the OpenAI API, the ollama one is off.
- `ENABLE_PERSISTENT_CONFIG=False`, so the Nix env vars are re-applied on every restart instead of being copied into the database once on first startup. Changes made in the admin UI do not survive a restart, while chats, uploaded files and user data stay in the database.
- Chats use native tool calling: the model decides when to search the web, fetch a page or run Python.
  - `search_web` returns title, link and snippet for 8 results.
  - `fetch_url` returns page text capped at 12,000 characters, with a 10 s load timeout so a dead site cannot stall the answer.
  - The code interpreter runs Python as WebAssembly (pyodide) in the browser tab, never on the host.
- Web search and code interpreter start enabled for every model. All other builtin tool groups are off because their schemas cost about 5.6k tokens per message.
- Context compaction runs automatically past 72k estimated tokens (or manually with `/compact`), reusing the loaded model so VRAM is not evicted.
- Every chat gets a default system prompt from `modules/system/services/llama-cpp/system-prompt.txt` through `DEFAULT_INTERFACE_SETTINGS` to avoid common AI writing habits.
- Documents: embeddings are computed inside open-webui on the CPU with `BAAI/bge-m3`. Hits are reordered by `BAAI/bge-reranker-v2-m3`. Both are multilingual. Running embeddings on the CPU keeps the chat model in VRAM.
- State lives under `/var/lib/private/open-webui` (symlinked from `/var/lib/open-webui`) and is persisted in `modules/system/impermanence.nix`. That keeps `webui.db`, folders, chats, memories and the cached Hugging Face models across reboots instead of re-migrating from an empty DB on every boot. Because `backups.nix` backs up `/persist`, restic picks it up too (including `hf_home` and `transformers_home` unless excluded).
- Switching onto a newly persisted `/var/lib/private/open-webui` while `open-webui.service` is already running layers the new `/persist` bind mount over the running process's idmapped `StateDirectory`, which makes ChromaDB fail with error `1032` (`attempt to write a readonly database`). Run `sudo systemctl restart open-webui.service` to rebuild the mount namespace.
- Browser voice mode uses `getUserMedia()` directly, and open-webui has no microphone picker. In Zen (Firefox), "Remember this decision" only remembers Allow and falls back to the PipeWire default mic. To keep a headset as the global default and use the laptop mic only in open-webui, leave it unchecked and pick the laptop mic in the popup.

## Web search

`searxng.nix` runs a private SearXNG bound to loopback with the JSON API on, using Google and Yandex. The self-hosted public instance keeps JSON closed. The local one also works away from home. The secret key is generated on first boot into `/var/lib/searx-secret/env`, never in the Nix store.

open-webui queries it directly. The Zed agent reaches it through the `mcp-searxng` MCP server set in `zed.nix`, which has the port written out because standalone home-manager cannot read the NixOS config. Change it there too if the port ever moves, and in Zen's `search.nix`.

## Editors

| Client | Model | Notes |
|---|---|---|
| Zed agent | `qwen4-35b-a3b` | `openai_compatible.llama-cpp` provider. `capabilities.tools = true` on each model, otherwise Zed sends no tools and the agent pastes code into the chat instead of editing files. Zed requires a key, so the wrapper sets `LLAMA_CPP_API_KEY=local` |
| Zed commit messages | `qwen4-35b-a3b` | native `commit_message_model`, usually already loaded so no swap, unavailable undocked |
| opencode | either of the two | `limit.context` per model (matching each `--ctx-size`, with 16k output for reasoning), otherwise it overflows and loops re-reading files. Compaction leaves 24k tokens free and does not run in the background, since llama-server has one slot. Variants set the thinking effort: `none`, `low`, `high` (same as unset) and `xhigh` on Qwen4, `none` and `thinking` on MiniCPM5. Qwen4 has no `medium` and llama-server rejects it |
| aider | `qwen4-35b-a3b` | `openai/` models via `openai-api-base`, context window in `.aider.model.metadata.json`, no auto-commits, no attribution lines |

### Voice in opencode

`opencode.nix` enables `@renjfk/opencode-voice` through `programs.opencode.cli` (`cli.json`), alongside `theme = "stylix"`. Because the plugin records on `ctrl+r`, `keybinds.session_rename` is set to `"none"` (`/rename` still works).

Speech-to-text runs locally through `pkgs.whisper-cpp-vulkan` (`whisper-cli`) with `ggml-large-v3-turbo-q5_0.bin` (548 MiB) linked into `~/.local/share/whisper-cpp/`. `pkgs.sox` and `pkgs.pulseaudio` (`pactl`) are on `PATH` so `sox` uses PipeWire's PulseAudio layer and `/stt-mic` can list input devices. Text-to-speech runs locally through `pkgs.piper-tts` (`piper --output_raw`) and `sox`/`play` with `en_US-ryan-high.onnx` (116 MiB) and its `.onnx.json` linked into `~/.local/share/piper-voices/`. All three model files are fetched with `pkgs.fetchurl` and linked through `xdg.dataFile`.

Text normalization points at `http://127.0.0.1:8081/v1` with `model = "qwen4-35b-a3b"` and `reasoningEffort = "none"`. It shares `llama-server`'s single slot. Undocked, `qwen4-35b-a3b` is unavailable, so speech-to-text falls back to raw whisper output and text-to-speech skips speaking.

On first launch, `opencode` downloads the npm package into `~/.cache/opencode/packages/@renjfk/`. Main keybinds: `ctrl+r` starts or stops recording (and opens an editable prompt dialog), `ctrl+x` then `r` submits directly, `ctrl+x` then `s` speaks the last reply, `ctrl+x` then `v` toggles auto-TTS and `escape` stops playback. `opencode-sandbox` links `cli.json` too, but it hides home and `/run`, so voice does not work inside the sandbox.

### Sandboxed opencode

`opencode-sandbox` runs opencode inside [sandbox-runtime](https://github.com/anthropics/sandbox-runtime) (bubblewrap, a filtering proxy and seccomp). It takes the same arguments as `opencode`, and in Zed it is the `opencode-sandbox` agent. Plain `opencode` stays unconfined.

- It can read and write only the folder it starts in. The rest of home, `/mnt`, `/run`, `/tmp` and `/var` are hidden, and `.git/hooks` and `.git/config` are read-only.
- It reaches llama-swap, the local SearXNG, GitHub and the npm, PyPI, crates.io and Go registries. Other sites are blocked. Add a site to `allowedDomains` in `opencode.nix`.
- Exported variables such as API keys do not get in. Sessions and logins are separate, in `~/.local/state/opencode-sandbox`, so the cloud accounts of plain `opencode` are not available.
- Nix builds, Docker and `git push` over SSH do not work inside.
- While it runs, empty placeholders such as `.bashrc` and `.gitmodules` show up in the project. They go away on exit, or on the next start if it was killed.

### Unattended runs

`opencode-night` (from `opencode.nix`) lets opencode work alone for hours:

```bash
opencode-night init ~/project                     # writes TASK.md, fill it in
opencode-night ~/project 45m                      # try it while you are around
opencode-night --setup "npm ci" ~/project 6h      # install dependencies first
```

It clones the project and runs opencode on the clone inside bubblewrap. The sandbox sees the clone and the Nix store, with no home folder, keys or network. Its only way out is a socket to llama-swap. `--setup` runs one command with network before the agent starts.

Every round is a fresh session that takes the next unchecked item of `TASK.md`, so a long night does not depend on compaction. It ends when all the items are ticked, after three rounds without a change, at the time limit or after 40 rounds. The machine stays awake meanwhile and memory is capped at 8 GB.

The result is one commit on a `night/<date>` branch in the project. Uncommitted changes and submodules are not part of the clone. Logs, the clone and the final `TASK.md` stay in `~/.local/state/opencode-night`, which has to be cleaned by hand. Starting a game stops llama-swap, so the agent stalls until it is back.

## Browser

In Zen:

- `@ai <question>` opens open-webui with the question filled in. Press Enter to send it, since open-webui 0.13 has no auto-send parameter.
- `@g-ai` opens Gemini.
- `@sx` searches the SearXNG instance, which is also the default engine.
- `@sl` searches the local SearXNG, for when the server is down. It uses the default preferences.

## Common tasks

```bash
curl -s 127.0.0.1:8081/running   # which model is loaded
journalctl -u llama-swap -f      # load, swap and CPU/GPU split details
journalctl -u open-webui -f      # search and fetch errors
```

After a model or settings change in open-webui, request `GET /api/models?refresh=true` (or reload the page) so the cached model list picks it up.

Changing the embedding model means documents uploaded earlier have to be re-indexed (Admin Panel, Documents, Reindex).

Adding a model: put the GGUF in `/mnt/external/llm` (mode 0644), then add an entry to `services.llama-swap.settings.models` with `mkModel`.
