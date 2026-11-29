<div align="center">

**English** | [中文](README.zh-CN.md)

<img src="docs/images/nightglide-logo.png" alt="Nightglide logo" width="128" />

# Nightglide CLI v1.0.0

> **Build beyond the horizon.**

[![Version](https://img.shields.io/badge/version-v1.0.0-4f86f7)](CHANGELOG.md)
[![Baseline](https://img.shields.io/badge/Oh%20My%20Pi-v18.20.2-1f6feb)](docs/OMP_BASELINE.md)
[![UI](https://img.shields.io/badge/TUI-Glide%20Fullscreen-7c5cff)](#features-overview)
[![i18n](https://img.shields.io/badge/language-zh%20%7C%20en-0ea5e9)](#6-bilingual-settings-and-layered-menus)
[![Approval](https://img.shields.io/badge/default%20approval-write%20(ask%20when%20risky)-10b981)](docs/SECURITY.md)
[![License](https://img.shields.io/badge/license-MIT-64748b)](docs/LICENSE_POLICY.md)

</div>

**Nightglide CLI** is a terminal AI coding assistant built on [**Oh My Pi (OMP) v18.20.2**](https://github.com/can1357/oh-my-pi). It keeps the full OMP engine, toolchain, extensions, and `~/.omp` ecosystem compatibility, and it does not overwrite or modify an existing `omp` command. On top of that it adds a self-managed **Glide fullscreen workbench**, **7 handcrafted themes with dual-side pixel scenes**, **5 selectable 10×5 pixel companions**, a **bilingual (`zh`/`en`) graphical interface**, **4-mode local/cloud routing**, and a default **`write` (ask-when-risky)** safety baseline.

---

## Table of Contents

- [Showcase Gallery](#showcase-gallery)
- [Features Overview](#features-overview)
- [Installation (v1.0.0)](#installation-v100)
- [Recommended IDEs, Terminals, and Fonts](#recommended-ides-terminals-and-fonts)
- [Quick Start, Shortcuts, and Docs](#quick-start-shortcuts-and-docs)
- [Security Model and Known Boundaries](#security-model-and-known-boundaries)
- [License and Attribution](#license-and-attribution)

---

## Showcase Gallery

<p align="center">
  <img src="docs/images/screenshots/hero-flight-sidebar.png" alt="Nightglide Flight theme with the sidebar expanded and a pixel companion" width="100%" />
</p>
<p align="center"><em>Default dark theme <code>nightglide-flight</code> (night-flight mode): parallax cloud seas along the top and bottom, with the sidebar and a 10×5 pixel companion opened by <code>Ctrl+N</code></em></p>

| Theme and workbench | Preview |
|---|---|
| **Flight (sidebar collapsed by default)**<br>The right sidebar stays collapsed so the conversation can take focus. Expand it any time from the top `[ ▸ Info ^N ]` control or with `Ctrl+N`. | <img src="docs/images/screenshots/flight-collapsed.png" alt="Flight theme with the sidebar collapsed" width="460" /> |
| **Iris (soft rainbow light theme)**<br>Soft pastel spectral clouds and a solar-halo highlight (`nightglide-iris`) | <img src="docs/images/screenshots/iris-clouds.png" alt="Iris light rainbow cloud theme" width="460" /> |
| **Daybreak (warm daylight dive)**<br>Warm ivory ground `#fffaf2` with shallow-sea light shafts and seagrass (`nightglide-daybreak`) | <img src="docs/images/screenshots/daybreak-dive.png" alt="Daybreak light dive theme" width="460" /> |
| **Abyss Trench (abyssal fluorescence)**<br>High-contrast deep-ocean trench with cool cyan light (`nightglide-abyss-trench`) | <img src="docs/images/screenshots/abyss-trench.png" alt="Abyss Trench deep dark theme" width="460" /> |
| **Cloudlight + Nebula Cat companion**<br>Bright clear-sky theme paired with the `cat` pixel companion (`nightglide-cloudlight`) | <img src="docs/images/screenshots/cloudlight-cat.png" alt="Cloudlight theme with the Nebula Cat companion" width="460" /> |
| **Aurora (curtain of light)**<br>Green and violet aurora curtains with a ridge silhouette (`nightglide-aurora`) | <img src="docs/images/screenshots/aurora-sidebar.png" alt="Aurora theme with the sidebar" width="460" /> |

<details>
<summary><strong>More screenshots: first-run wizard, graphical settings, the /summary overlay, and the 80×24 narrow layout</strong></summary>

| Surface | Preview |
|---|---|
| **First-run screen and wizard (`/setup`)**<br>A 46×5 solid-block `NIGHTGLIDE` wordmark with a starfield ripple entrance | <img src="docs/images/screenshots/setup-splash.png" alt="Nightglide setup splash screen" width="460" /> |
| **Graphical settings (`/settings`)**<br>Category rail on the left; theme cards, motion toggle, and a live pixel-companion preview on the right | <img src="docs/images/screenshots/settings-appearance.png" alt="Nightglide graphical settings, Appearance" width="460" /> |
| **Task summary overlay (`/summary`)**<br>Offline local facts (turns, tools, files, subagents) plus an on-demand AI summary | <img src="docs/images/screenshots/summary-overlay.png" alt="Nightglide task summary overlay" width="460" /> |
| **80×24 narrow layout**<br>The sidebar and scene bands collapse automatically and model status moves into the status bar, so the editor stays usable | <img src="docs/images/screenshots/narrow-80x24.png" alt="Nightglide 80x24 narrow terminal layout" width="460" /> |
| **Web stats (Flight Dark, Chinese)**<br>`nightglide stats` local dashboard: geometric `N` mark, Flight Dark colors, and a live `中 / EN` switch | <img src="docs/images/screenshots/stats-web-dark.png" alt="Nightglide Stats web dashboard in the Flight Dark theme (Chinese)" width="460" /> |
| **Web stats (Cloudlight, EN)**<br>One click switches to the Cloudlight light theme and between Chinese and English, with session cost, traces, tools, and compaction savings | <img src="docs/images/screenshots/stats-web-light.png" alt="Nightglide Stats web dashboard in the Cloudlight theme (English)" width="460" /> |

</details>

---

## Features Overview

### 1. Glide Fullscreen TUI

- **Self-managed alt-screen layout**: `TUI.setScreenProvider` takes over the full window. Dynamic pixel scene bands sit at the top and bottom, the middle holds the main conversation and an information sidebar that is collapsed by default, and the bottom is a fixed input card plus a status bar. The classic inline entry point has been removed.
- **Stable review and anchoring**: the mouse wheel and `PgUp`/`PgDn` scroll back through long output. While you are reviewing, the top 3 rows stay anchored so streaming output cannot pull the view back to the bottom. Press `End`, or click the top `↑ Scrolled back · End or click to return` label, to jump back to the live tail.
- **G3 content cards and bilingual approval prompts**: user message cards, the `✦ Nightglide` reply header, tool and diff cards, and bilingual approval prompts are unified. This fixes approval keys `[y]`/`[s]`/`[n]` being written into the draft while the input has focus, and it supports safe approval with `Ctrl+Q` / `Ctrl+Enter`.
- **Collapsible information sidebar (`Ctrl+N`)**: collapsed by default. Click the top `[ ▸ Info ^N ]` control or press `Ctrl+N` to expand it. It then shows:
  - the pixel companion and live status (Standby / Thinking / Tools / Done)
  - the current model, provider, route (`Route: …`), and retry-fallback hint (`↩ Fell back to …`)
  - a thinking-effort bar drawn from the value actually in effect (models that cannot think show `Not supported by this model` or `—`)
  - context usage (`—` when the window is unknown) and `Workspace`, truncated so the tail of the path is kept
  - a click-to-expand subagent list and a bottom `✦ Summary /summary` pill
  - below 100 columns, the sidebar hides on its own and the model segment returns to the bottom status bar

### 2. 7 Handcrafted Themes

Nightglide removes the upstream default theme pack and ships **7 themes** (**3 light + 3 dark + 1 aurora**). `resolveFramePalette` derives the frame and export colors directly from the theme JSON. `/theme <name>` (short name or alias) switches and persists immediately:

| Category | Theme ID | `/theme` short name | Scene family | Look |
|---|---|---|---|---|
| **Dark** | `nightglide-flight` | `flight` *(default dark / `dark`)* | `flight` | Late-night starfield, front-and-back parallax clouds, and a thin gold light band |
| **Dark** | `nightglide-abyss` | `abyss` | `dive` | Deep blue-green water, slanted surface light shafts, swaying seagrass, and bubble particles |
| **Dark** | `nightglide-abyss-trench` | `abyss-trench` / `trench` | `dive` | Very deep trench, high-contrast cyan fluorescence, and faint drifting plankton |
| **Light** | `nightglide-cloudlight` | `cloudlight` *(default light / `light`)* | `flight` | Bright blue-white sky, soft clouds along the top and bottom, and warm gold daylight |
| **Light** | `nightglide-daybreak` | `daybreak` | `dive` | Warm ivory ground (`#fffaf2`) with clear shallow-sea light shafts and coral accents |
| **Light** | `nightglide-iris` | `iris` | `flight` | Light rainbow cirrus, with violet, pink, mint, and gold spectral highlights |
| **Aurora** | `nightglide-aurora` | `aurora` | `aurora` | Green-to-violet aurora curtains, a startup sweep, and a dark ridge silhouette |

> **Compatibility and custom themes**: legacy `dark` / `light` map automatically to `nightglide-flight` / `nightglide-cloudlight`. User themes (`~/.omp/agent/themes/*.json`) still work, and Nightglide synthesizes a matching frame and scene palette for them. Scene speed and detail density follow the **thinking level that is actually in effect**. Pass `--motion none`, or turn motion off in `/settings`, to lock a static frame.

### 3. 5 Pixel Companions

The top of the sidebar shows a **10×5 half-block (`10×10` pixel) sprite companion**. It reacts only to real session state (`idle` / `thinking` / `tools` / `done`) and never fakes reasoning progress. Preview it live and pair it with any theme under `/settings` → Appearance:

| Style (`nightglide.robotStyle`) | Chinese name | English name | Look |
|---|---|---|---|
| `auto` *(default)* | 跟随主题 | Match theme | Flight uses `glider`, Dive uses `diver`, Aurora uses `prism` |
| `glider` | 夜航机甲 | Sky Glider | Rounded streamlined helmet with lit side wings |
| `cat` | 星云猫耳 | Nebula Cat | Pointed cat ears, blush highlights, and a swaying tail |
| `owl` | 夜鸮领航 | Night Owl | Feather ear tufts, large round night-vision eyes, and folded wings |
| `diver` | 深海潜航 | Deep Diver | Round porthole helmet and lively twin fins |
| `prism` | 极光星灵 | Aurora Sprite | Floating halo and a prism-sprite core |

At `cellPixels=1` (Terminal.app), in `NO_COLOR` monochrome, with the ASCII symbol set, and in a height-limited terminal, the companion drops to a clear character block or a one-line badge such as `[✦◠✦]`.

### 4. `/summary` Task Summary

- Open it with `/summary` or the sidebar-bottom `✦ Summary /summary` pill, which shows `TaskSummaryOverlayComponent`.
- **Zero model calls and zero cost by default**: it first summarizes, offline, the real turn count, recent question and reply excerpts, in-flight and historical tool-call counts and errors, files that were modified, and subagent status. Credential patterns are filtered automatically.
- **Explicit trigger and a visible cost**: it states how many redacted messages, and roughly how many characters, will be sent to the current model. A one-shot read-only request runs only when you press `Enter` / `g` or click `[ ✦ Generate AI Summary ]`. `Esc` cancels it. It **never rewrites the original session history**.

### 5. Four-Mode Model Routing

Modes are `manual`, `local`, `balanced`, and `performance`.

Set `nightglide.routingMode`, and the optional pinned local selector `nightglide.localModel`, in the setup wizard (`/setup`) or under `/settings` → Model. They take effect when a session is created, and they cover 10 chat roles plus subagent `@role` mentions:

| Routing mode | Behavior | When no local model is available |
|---|---|---|
| `manual` *(default)* | Leave your configured model and per-role settings unchanged | Run the original configuration |
| `local` | Bind the session and subagent chat roles to a local endpoint (such as `omlx`, `ollama`, `lm-studio`, `vllm`, `llama.cpp`, or a loopback address). The fallback chain is local-only, and a subagent cannot pin a cloud model per call | Try once at startup to refresh local services. If no usable local model remains, fail fast and refuse to start |
| `balanced` | `default`/`slow`/`plan`/`commit` keep a strong model and put a local fallback in front of it. `smol`/`task`/`memory`/`tiny`/`widget` prefer local | Fall back to the original configuration and do not inject a fallback chain |
| `performance` | Small roles and subagents (`smol`/`task`/`advisor`/`memory`/`tiny`/`widget`) point at the strongest default model and also carry a local fallback | Still use the strongest model, and omit the local entry from the chain |

> Boundary: **kind roles** such as `vision`, `image`, `web`, `speech`, `dictation`, and `judge`, and an extension's own logic, are not overwritten by chat routing. See [docs/SECURITY.md](docs/SECURITY.md).

### 6. Bilingual Settings and Layered Menus

- **Language (`nightglide.language`)**: `zh` (Chinese, the default), `en` (English), and `auto` (reads `LC_ALL` / `LC_MESSAGES` / `LANG`). Switching under `/settings` → Language applies immediately, with no restart. The body text of embedded upstream OMP Advanced entries stays in English.
- **Graphical settings (`/settings`)**: at `≥100` columns, a category column on the left, cards, segments, and level bars on the right, and a bilingual key hint along the bottom. Narrower terminals switch to a single-column navigator. The page covers **Appearance / Model / Approval / Notifications / Session / Language / Advanced** (7 categories).
- **Three command tiers (`/` and `/more`)**: 93 built-in commands are split into common (20, listed when you type `/`), standard (21, found by typing the name), and advanced (52, collapsed by default behind the first-row “＋ Show advanced commands” toggle in `/more`). Typing the full name or an alias still runs a hidden command. Extension, skill, and template commands are not hidden.
- **Provider and model flow (`/provider` · `/login` · `/model`)**:
  - `/login` and `/setup` are trimmed to account login such as OAuth and device code, and the first row offers “＋ Add a custom provider”.
  - `/provider` adds, edits, and deletes custom endpoints by name, Base URL, API style (OpenAI-compatible `/v1/chat/completions` or Anthropic-compatible `/v1/messages`), and API key (masked input). Config is written to `~/.omp/agent/models.yml` (the first rewrite keeps `models.yml.bak`). Keys are stored in `~/.omp/agent/agent.db`. Entries that ship their own `models` list keep an inline key, per the OMP spec. After a save, Nightglide requests `/models` to discover models.
  - `/model` lists only providers that are currently available.

---

## Installation (v1.0.0)

Nightglide CLI reuses a compatible existing `~/.omp` config, credential store, and session directory. It **never overwrites or modifies an existing `omp` command** on the machine.

### Option 1: macOS and Linux via Homebrew

```bash
brew tap Aoody743/nightglide
brew install nightglide
```

Or install with one line:

```bash
brew install Aoody743/nightglide/nightglide
```

### Option 2: Debian and Ubuntu via APT

**Option A — GitHub Pages APT repository:**

```bash
echo "deb [trusted=yes] https://aoody743.github.io/nightglide-cli/apt stable main" | sudo tee /etc/apt/sources.list.d/nightglide.list
sudo apt update && sudo apt install nightglide
```

**Option B — install the GitHub Releases `.deb` directly:**

```bash
# x86_64 (amd64)
sudo apt install ./nightglide_1.0.0_amd64.deb

# ARM64 (arm64)
sudo apt install ./nightglide_1.0.0_arm64.deb
```

### Option 3: Prebuilt binaries (GitHub Releases)

Download the standalone `v1.0.0` archive for your OS and architecture from GitHub Releases, check the hash, and install it onto `PATH` (for example `~/.local/bin` or `/usr/local/bin`):

```bash
tar -xzf nightglide-v1.0.0-<os>-<arch>.tar.gz
install -m 0755 nightglide ~/.local/bin/nightglide
nightglide --version   # nightglide/1.0.0
```

### Option 4: Source launcher (`./nightglide` / `scripts/install.sh`)

For developers, or anyone tracking the `codex/nightglide` branch. This needs Bun `>= 1.4.4` and a Rust toolchain to build the native plugin `pi_natives`:

```bash
git clone https://github.com/Aoody743/nightglide-cli.git "Nightglide CLI"
cd "Nightglide CLI"
git submodule update --init vendor/omp

cd vendor/omp
bun install
bun run build:native

# Return to the repository root to run Nightglide, or install the launcher to ~/.local/bin/nightglide
cd ..
./nightglide --version           # nightglide/1.0.0
bash scripts/install.sh          # installs to ~/.local/bin/nightglide (does not touch a global omp)
```

> Build flags, environment variables, and troubleshooting are in [docs/INSTALL.md](docs/INSTALL.md). The source launcher restores the working directory (`OMP_LAUNCH_CWD`), isolates a foreign `bunfig.toml`, and protects loopback addresses with `NO_PROXY` so a system proxy cannot hijack local models on `127.0.0.1`.

---

## Recommended IDEs, Terminals, and Fonts

The top and bottom scenes, pixel companions, and borders use a lot of **24-bit truecolor** and the half-block character (`▀`). The terminal emulator and the font decide how fine the scene is and how smooth the edges look.

### 1. Top-Tier Truecolor Half-Block Terminals

These terminals support **24-bit truecolor** and draw `▀` (Unicode Upper Half Block) themselves, or align it with no gap, so `cellPixels=2` can show the finest clouds, light shafts, and aurora gradients:

| Terminal | Platform | Pixel rendering | Recommended setup |
|---|---|---|---|
| **Ghostty** *(strongly recommended)* | macOS / Linux | Self-drawn block glyphs, native truecolor, and GPU acceleration, with no gap between half-blocks | `brew install --cask ghostty`. A sample config is below |
| **iTerm2** | macOS | Self-drawn block glyphs and truecolor, with rich mouse support and shortcuts | Settings › Profiles › Text › Font: pick a recommended monospace font. Turn on Unlimited Scrollback and Report Mouse |
| **WezTerm** | macOS / Linux / Windows | Rust and GPU rendering, with strong native half-blocks and Nerd Font fallback | Use `front_end = "WebGpu"` or the default OpenGL, and a 14pt monospace font |
| **Kitty** | macOS / Linux | GPU acceleration, built-in vector block drawing, and the full Kitty keyboard protocol | `font_size 14` and `modify_font cell_height 100%` keep vertical pixels tight |
| **Alacritty** | macOS / Linux / Windows | Lightweight GPU rendering and truecolor, with regular block-glyph drawing | Set `[font] size = 14` and truecolor `TERM=xterm-256color` |

**Recommended Ghostty config (`~/.config/ghostty/config`):**

```ini
font-family = "NeoX Mono 1.4"
# If NeoX Mono is not installed, an open-source alternative works:
# font-family = "JetBrains Mono"
font-size = 14
window-width = 140
window-height = 40
```

### 2. AI and Code IDEs

Nightglide can run in its own terminal beside an IDE, or inside the built-in terminal of the IDEs below:

| IDE | How to use it |
|---|---|
| **VS Code** | Open the integrated terminal (`Ctrl+\``) or split the editor beside it. Set `"terminal.integrated.gpuAcceleration": "on"` and `"terminal.integrated.minimumContrastRatio": 1` (so the editor does not recolor dark or light theme contrast), and confirm `COLORTERM=truecolor`. |
| **Cursor** | Uses the Chromium / VS Code terminal engine. A useful layout is the editor or Agent on the left and a persistent `nightglide` column on the right for `/plan`, `/summary`, or local `omlx` routing. Turn off minimum-contrast recoloring so the theme palette stays true. |
| **Antigravity** | Run Nightglide in the built-in terminal or a side-by-side task panel. Keep 24-bit truecolor and a width of at least 100 columns so `Ctrl+N` can open the sidebar and the pixel companion. |
| **Zed** | Zed's GPU terminal handles truecolor and `▀` half-blocks well. In Zed `settings.json`, set `"terminal": { "font_family": "JetBrains Mono", "font_size": 14 }` (or `NeoX Mono 1.4`). |

### 3. Fonts and macOS Terminal.app

- **Recommended fonts**:
  - **NeoX Mono** (`NeoX Mono 1.4`): the face this project was visually tuned against on real hardware. All rights reserved. The repository does not ship the font file; install it yourself. It is a single Regular weight, and the terminal synthesizes bold.
  - **Open-source alternatives**: [**JetBrains Mono**](https://www.jetbrains.com/lp/mono/) (Apache 2.0), [**Fira Code**](https://github.com/tonsky/FiraCode) (SIL OFL 1.1), and any **Nerd Fonts** patched face if you turn on the `nerd` icon set in `/settings`.
- **Built-in macOS Terminal.app**:
  - Terminal.app is 256-color only, and the font's built-in `▀` leaves gaps between rows with some faces. Nightglide detects `TERM_PROGRAM=Apple_Terminal` and switches to `cellPixels=1` (full-cell background color) plus a tuned `scene256` grid palette, so the picture stays clean and unbroken.
  - `scripts/terminal-profile.sh` (or `--default`) creates or updates a 140×40, NeoX Mono 14pt profile named `"Nightglide"`.
  - Override detection with `NIGHTGLIDE_SCENE_PIXELS=2` (force half-cell) or `NIGHTGLIDE_SCENE_PIXELS=1` (force full-cell).
  - **Selecting text with the mouse**: Glide captures the mouse wheel by default. In Terminal.app and similar terminals, hold **Option (`⌥`) and drag** to select text natively, or use the built-in `/copy` command.

---

## Quick Start, Shortcuts, and Docs

### Quick Start

```bash
# 1. Start Nightglide in any project directory (the first launch runs the setup wizard)
nightglide

# 2. Common flags and subcommands
nightglide --version                  # prints nightglide/1.0.0
nightglide stats                      # open the local Nightglide Stats web dashboard (Flight / Cloudlight themes, plus a 中/EN switch)
nightglide --motion none              # turn motion off (static frame; behavior is unchanged)
nightglide --approval-mode always-ask # temporarily switch to always-ask
nightglide -p "explain this repository structure"  # non-interactive print mode (risky tools are denied; pass --auto-approve explicitly for a fully automatic run)
nightglide --profile work             # use an isolated config profile
```

### Keybindings

| Shortcut | Action |
|---|---|
| `Ctrl+N` | Expand or collapse the right information sidebar (or click the top `[ ▸ Info ^N ]` / `[ ▾ Hide ]`) |
| `Shift+Tab` | Cycle the thinking levels the current model supports |
| `Ctrl+T` | Toggle the thinking display |
| `Ctrl+P` / `Shift+Ctrl+P` | Switch to the next / previous model |
| `PgUp` / `PgDn` / mouse wheel | Scroll back through history in the Glide conversation panel |
| `End` / click `↑ Scrolled back` | Return to the bottom and follow the latest output again |
| `Ctrl+O` | Expand or collapse tool-call details (and error-banner details) |
| `Ctrl+Q` / `Ctrl+Enter` | Safely approve a pending tool call in the approval dialog |
| `Esc` / `Ctrl+C` | Interrupt the current generation or close the current overlay; `Ctrl+D` quits |

### Core Slash Commands

| Command | Description |
|---|---|
| `/setup` | Reopen the first-run wizard (OAuth login, custom provider, routing, glyphs, theme) |
| `/theme [name]` | Show the current theme or switch immediately (for example `/theme iris`, `/theme abyss-trench`) |
| `/settings` | Open the Glide graphical settings (Appearance, Model, Approval, Notifications, Session, Language, Advanced) |
| `/summary` | Open the task-summary overlay (offline local facts first, then an explicit AI summary on demand) |
| `/more` | Browse common and standard commands and extensions by group. The first-row toggle reveals 52 advanced commands |
| `/provider` | Add, edit, or delete a custom Base URL provider (OpenAI- or Anthropic-compatible) |
| `/login` | Sign in to an OAuth or device-code provider, or start adding a custom provider |
| `/model` | Switch models among providers that are currently available |
| `/export` | Export the current session as a standalone HTML file tinted with the Nightglide Flight Dark or Cloudlight theme |
| `/copy` | Copy a reply or a code block |
| `/exit` | Quit cleanly, restore the terminal, and write the conversation back into the terminal's native scrollback |

### Documentation

| Document | Contents |
|---|---|
| [docs/INSTALL.md](docs/INSTALL.md) | Homebrew, APT, prebuilt packages, and source builds; terminal and font setup; smoke checks |
| [CHANGELOG.md](CHANGELOG.md) | Full changelog for `v1.0.0 (2026-11-27)` |
| [docs/SECURITY.md](docs/SECURITY.md) | Default approval policy, `~/.omp` protection, routing scope, and the security boundary |
| [docs/CURRENT_STATE.md](docs/CURRENT_STATE.md) | Current implementation snapshot, verification boundaries, and open items |
| [docs/PRODUCT_DIRECTION.md](docs/PRODUCT_DIRECTION.md) | Product boundaries and the design rules for themes, motion, layout, and interaction |
| [docs/DEVELOPMENT_PLAN.md](docs/DEVELOPMENT_PLAN.md) | Phase task log (S1–S5, G1–G6, P3–P4) |
| [docs/OMP_BASELINE.md](docs/OMP_BASELINE.md) | `vendor/omp` baseline version and fork layout |
| [docs/UPSTREAM_SYNC.md](docs/UPSTREAM_SYNC.md) | Workflow and regression gates for syncing `codex/nightglide` with upstream `can1357/oh-my-pi` |
| [docs/LICENSE_POLICY.md](docs/LICENSE_POLICY.md) | MIT license, dependency admission rules, and font and trademark boundaries |
| [docs/P4_RELEASE_CHECKLIST.md](docs/P4_RELEASE_CHECKLIST.md) | Pre-package checks and the cross-platform acceptance list for the v1.0.0 release |

---

## Security Model and Known Boundaries

Nightglide's security and permission model is the native OMP engine with a tighter default. The full technical detail is in [docs/SECURITY.md](docs/SECURITY.md) and [docs/P4_RELEASE_CHECKLIST.md](docs/P4_RELEASE_CHECKLIST.md):

1. **Default `write` (ask when risky)**: reads and workspace file writes are allowed by default. Command execution (`bash`, `eval`), subagents (`task`), and dangerous commands prompt in interactive mode, and are denied by default in non-interactive mode (`-p` / RPC / ACP). A fully automatic run needs an explicit `--auto-approve` or `--approval-mode yolo`.
2. **`~/.omp` privilege protection**: `tools.restrictedFolders` includes `["~/.omp"]` by default. Reads and writes of that directory always prompt, and the choice cannot be remembered. A project `.omp/config.yml` can only **tighten, never loosen**, the global approval level or the restricted-folder list.
3. **An honest boundary, not an OS sandbox**: rule-based approval does not replace an OS sandbox. In `yolo` mode, dangerous commands are not prompted. Approving a `task` once authorizes that subagent to run as `yolo` (a per-tool user `deny` still applies). `local` routing constrains only session and subagent chat models, not kind roles such as `web` / `image` / `speech` / `dictation` / `vision`. Config and credentials stay in `~/.omp` and are not data-isolated from an existing OMP environment.
4. **Ongoing verification**: as of the `v1.0.0` release, static checks, type checks, launcher gates, the `packages/tui` and Nightglide-related test sets, and Ghostty / Terminal.app static visual checks have passed. Long-session stress tests, running inside `tmux`, Chinese IME candidate-window placement, and continuous motion recordings are tracked in [docs/CURRENT_STATE.md](docs/CURRENT_STATE.md) and [docs/P4_RELEASE_CHECKLIST.md](docs/P4_RELEASE_CHECKLIST.md).

---

## License and Attribution

- This project is released under the **MIT License**. See [LICENSE](LICENSE) and [docs/LICENSE_POLICY.md](docs/LICENSE_POLICY.md).
- **Upstream attribution**: Nightglide CLI is derived from [**can1357/oh-my-pi**](https://github.com/can1357/oh-my-pi) (`v18.20.2`). Thanks to the upstream authors and copyright holders **Mario Zechner**, **Can Bölük**, and **Stencil Labs, Inc.**, and to every open-source contributor.
- Full third-party copyright and license notices are in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
