<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AntiBluff/.github/main/assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/AntiBluff/.github/main/assets/banner-light.svg" />
    <img alt="AntiBluff — Don't let your dependencies surprise you" src="https://raw.githubusercontent.com/AntiBluff/.github/main/assets/banner-light.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <a href="https://antibluff.com"><img src="https://img.shields.io/badge/Website-antibluff.com-0f766e?style=flat-square" alt="Website" /></a>
  <a href="https://github.com/AntiBluff/antibluff-desktop-app/releases/latest"><img src="https://img.shields.io/github/v/release/AntiBluff/antibluff-desktop-app?style=flat-square&color=10b981&label=Desktop%20App" alt="Latest Desktop Release" /></a>
  <a href="https://github.com/AntiBluff/antibluff-engine/releases/latest"><img src="https://img.shields.io/github/v/release/AntiBluff/antibluff-engine?style=flat-square&color=2563eb&label=Engine%20CLI" alt="Latest Engine Release" /></a>
  <img src="https://img.shields.io/badge/Platforms-macOS%20%7C%20Windows%20%7C%20Linux-52525b?style=flat-square" alt="Platforms" />
  <img src="https://img.shields.io/badge/License-MIT-3b82f6?style=flat-square" alt="MIT License" />
</p>

<p align="center">
  <strong><a href="https://github.com/AntiBluff/antibluff-desktop-app/releases/latest">Download Desktop App</a></strong>
  &nbsp;&middot;&nbsp;
  <a href="https://antibluff.com">Visit Website</a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/AntiBluff/antibluff-desktop-app">Desktop App Repo</a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/AntiBluff/antibluff-engine">Engine &amp; CLI Repo</a>
</p>

---

**AntiBluff** is a free, open-source supply-chain malware scanner and pre-install firewall for developer workstations. Advisories only match known reports — **AntiBluff reads the actual code** across packages, IDE plugins, creative tools, and browser extensions **without ever executing it.**

<p align="center">
  <a href="https://github.com/AntiBluff/antibluff-desktop-app/blob/main/assets/demo.mp4">
    <img src="https://raw.githubusercontent.com/AntiBluff/antibluff-desktop-app/main/assets/demo.gif" alt="AntiBluff Desktop App Demo" width="100%" />
  </a>
  <br />
  <sub><em>AntiBluff Desktop App — native GPU-accelerated Rust (GPUI) interface for macOS, Windows, and Linux.</em></sub>
</p>

---

## Tested on 500 Unseen Packages

We evaluated AntiBluff on **500 unseen npm and PyPI packages** — 250 malicious and 250 safe:

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AntiBluff/.github/main/assets/benchmark-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/AntiBluff/.github/main/assets/benchmark-light.svg" />
    <img alt="Benchmark: 249/250 malicious packages caught (99.6%), 1 missed, 2 false positives" src="https://raw.githubusercontent.com/AntiBluff/.github/main/assets/benchmark-light.svg" width="100%" />
  </picture>
</p>

---

## From Install to Daily Audit

### 1. Block risky installs before code runs
Turn on install protection once, then keep using `npm`, `yarn`, `pnpm`, `pip`, `pip3`, `uv`, or `brew` as usual. `antibluff-shim` stages the download-only artifact and scans it before your package manager executes anything.

```text
$ npm install demo-build-helper

  Scanning package...
  ✕ Install blocked
    Install hook targets SSH keys (package.json:13). No code ran.
```

### 2. Review the exact finding
Every alert explains what triggered it and points straight to the file and line number when available. Safe marks are persisted locally with one-click undo.

```json
// package.json — Line 13 (redacted)
"scripts": {
  "postinstall": "[upload SSH keys]"
}
```

### 3. Rescan daily in the background
Native OS schedulers (`launchd`, `systemd`, Windows Task Scheduler) run daily audits even when the app is closed. Newly added browser extensions in Chrome, Brave, Edge, and Arc are automatically quarantined until scanned.

---

## How AntiBluff Works

### Workstation Architecture

Everything runs locally on your machine — no account required, no license to activate, and no package source uploaded unless you opt in to a Stage-4 AI endpoint.

```mermaid
flowchart LR
  subgraph Triggers["Entry Points &amp; Gates"]
    CLI["CLI Installs (npm, yarn, pnpm, pip, uv, brew)"]
    EXT["New Browser Extension (Chrome, Brave, Edge, Arc)"]
    SCHED["OS Daily Audit (launchd, systemd, Task Scheduler)"]
    USER["Manual Scan (Desktop UI / Tray)"]
  end

  subgraph App["antibluff-desktop-app (Rust + GPUI)"]
    SHIM["antibluff-shim (download-only stage)"]
    IPC["Fail-closed IPC Server (127.0.0.1:47921)"]
    WATCH["Extension Quarantine Guard"]
    DISC["13-Ecosystem Discovery"]
    STORE["Local Stores (inventory.db, usage.db, report-cache.redb)"]
  end

  subgraph Engine["antibluff-engine (in-process or CLI)"]
    PIPE["5-Stage Detection Pipeline"]
  end

  CLI --> SHIM --> IPC
  EXT --> WATCH --> IPC
  SCHED --> IPC
  USER --> IPC
  DISC --> STORE
  IPC --> PIPE
  PIPE --> STORE
  PIPE -->|"Allow / Block / Quarantine"| CLI
```

### 5-Stage Detection Pipeline

Every target — whether an npm tarball, Python wheel, Homebrew formula, CRX3 browser extension, native binary, or local folder — flows through the same deterministic pipeline in [`antibluff-engine`](https://github.com/AntiBluff/antibluff-engine):

```mermaid
flowchart TD
  IN["Target Spec (npm, PyPI, Homebrew, Extension, URL, Local Path)"]

  S0["Stage 0 · Fetch &amp; Safe Unpack — magic-byte classification, traversal &amp; symlink guards, CRX3 / wheel / tar / zip"]
  S1["Stage 1 · Advisory &amp; Provenance — OSV / CVE lookup, CVSS scoring, registry metadata, trusted-provider catalog"]
  S2["Stage 2 · Deep Static Analysis — Tree-sitter AST taint (JS, TS, Python, Bash, Ruby), YARA, deobfuscation, BiDi &amp; install-hook audits, custom skills"]
  S3["Stage 3 · Binary &amp; Wasm Triage — ELF, Mach-O, PE, and WebAssembly inspection + optional headless Ghidra"]
  S4["Stage 4 · Optional AI Auditor — OFF by default; BYOK or local Ollama for flagged snippets only"]

  OUT["Verdict: CLEAN · LOW_RISK · SUSPICIOUS · MALICIOUS_OR_CRITICAL  +  Risk Score  +  SARIF / JSON / UI Report"]

  IN --> S0 --> S1 --> S2 --> S3 --> S4 --> OUT
```

> **Fail-closed by design:** If a pre-install scan errors out or loses its IPC connection, `antibluff-shim` denies installation rather than letting unverified code run. Bypass any time with `ANTIBLUFF_BYPASS=1`.

---

## 13 Ecosystems Covered

One desktop app discovers and monitors every install source on your machine automatically:

| Category | Supported Ecosystems |
|---|---|
| **Packages** | `npm` · `PyPI` · `Homebrew` |
| **IDE &amp; Tool Plugins** | `VS Code` · `Cursor` · `Neovim` · `Obsidian` · `Figma` · `Insomnia` · `Oh My Zsh` · `Raycast` · `ComfyUI` |
| **Browser Extensions** | `Chrome` · `Brave` · `Edge` · `Arc` *(with real-time quarantine guard)* |
| **CLI Pre-Install Gate** | `npm` · `yarn` · `pnpm` · `pip` · `pip3` · `uv` · `brew` |

---

## Local-First Privacy Model

| Layer | What Happens |
|---|---|
| **On your machine** | AntiBluff reads installed code locally without executing it. No account or sign-in required. |
| **Advisory lookups** | Only package names and versions are sent to [OSV.dev](https://osv.dev) to check known advisories. |
| **Optional AI review** | **Off by default.** If you enable it, bring your own key (Anthropic, OpenAI, Gemini, or local Ollama) — only flagged snippets are sent to your chosen endpoint. |
| **Custom detection skills** | Drop `SKILL.md`, custom `questions.json`, or `rules/*.yar` into `~/.antibluff/skills/` to extend detection without editing code. |
| **Verified releases** | Signed and Apple-notarized macOS builds, plus `.sha256` sidecars and `SHA256SUMS.txt` on every cross-platform release. |

---

## Repositories

| Repository | Description | Language &amp; Stack |
|---|---|---|
| **[`AntiBluff/antibluff-desktop-app`](https://github.com/AntiBluff/antibluff-desktop-app)** | Native GPU-accelerated desktop app, 13-ecosystem discovery, `antibluff-shim` pre-install gate, browser extension guard, scheduled daily audits, and auto-updater. | Rust · GPUI · SQLite WAL · `notify` |
| **[`AntiBluff/antibluff-engine`](https://github.com/AntiBluff/antibluff-engine)** | Modular 5-stage supply-chain detection engine and standalone `antibluff` CLI with SARIF/JSON output, Tree-sitter AST taint, YARA, binary/Wasm triage, and optional LLM auditor. | Rust · Tokio · Tree-sitter · YARA · `redb` |

### Quick Start (CLI)

```bash
# Scan an npm or PyPI package without installing or executing it
antibluff scan npm:lodash
antibluff scan pypi:requests

# Scan a local package and emit SARIF for CI
antibluff scan ./my-package --format sarif --output report.sarif
```

---

## FAQ

<details>
<summary><strong>How is AntiBluff different from <code>npm audit</code>?</strong></summary>
<br />
<code>npm audit</code> checks known vulnerability advisories. AntiBluff checks advisories <em>and</em> statically reads the package code itself — catching unreported malware, obfuscated install hooks, credential stealers, and suspicious binaries.
</details>

<details>
<summary><strong>Does AntiBluff execute the code it scans?</strong></summary>
<br />
No. Scans are purely static and never run package scripts or binaries. If AntiBluff blocks a package during install, that package never executes.
</details>

<details>
<summary><strong>Do I need an AI account or API key?</strong></summary>
<br />
No. All core detection stages work completely without AI. Optional Stage-4 review is off by default and supports BYOK providers as well as fully local models via Ollama.
</details>

<details>
<summary><strong>Which platforms are supported?</strong></summary>
<br />
macOS (Apple Silicon, Developer ID signed &amp; notarized), Linux (x86_64), and Windows (x86_64).
</details>

---

<p align="center">
  <sub>MIT Licensed &middot; <a href="https://antibluff.com">antibluff.com</a> &middot; Built in Rust for safer developer workstations.</sub>
</p>
