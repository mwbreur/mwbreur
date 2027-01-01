<div align="center">

<img src="assets/hero-banner.jpg" alt="Systems · Networks · Local AI" width="100%" />

[![Portal](https://img.shields.io/badge/Portal-portal.mwbreur.eu-6366f1?style=for-the-badge&logo=cloudflare&logoColor=white)](https://mwbreur.github.io/NodeDeck/)
[![3D Topology](https://img.shields.io/badge/Live_Demo-NetPrism_3D-0ea5e9?style=for-the-badge&logo=threedotjs&logoColor=white)](https://mwbreur.github.io/NetPrism/)
[![Network Scanner](https://img.shields.io/badge/Live_Demo-Network_Scanner-f59e0b?style=for-the-badge&logo=rust&logoColor=white)](https://mwbreur.github.io/network-scanner-ui/)
[![Play RTS](https://img.shields.io/badge/Play_Live-C%26C_Generals_HTML5-10b981?style=for-the-badge&logo=webgl&logoColor=white)](https://mwbreur.github.io/cnc-generals-html5/)
[![GitHub](https://img.shields.io/badge/GitHub-mwbreur-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/mwbreur)

</div>

---

## 👋 Hi, I'm Michiel

I've been using PCs since I was 9 and working in IT since I was 15. I've seen it "all" — started with DOS, all the way up to what's available now: Windows 11, Ubuntu, Garuda... and to this day I still support machines running DOS or Novell DOS.

I started programming back in the Turbo Pascal 7 days, then drifted more to the hardware side. A bit of this and that: built 286s and 386s, Pentium 60, 2, 3, 4, AMD, and everything up to now. Built servers, worked in a datacenter as support, built my own Xeon and Opteron servers.

Then AI came along and I wanted to take a look at that. I kind of got sick and tired of paying for online services, so I decided to run my own stuff. Took a GTX 1080, started at 13 tokens a second, and after a lot of work got it to 50–60. Same thing with my RTX 2080: started at 30, now 130 tokens a second. Thank you Qwen4, Limbo and Strata.

Most of the projects below were born the same way: I use a lot of software, felt something was missing from it, and thought — hey, why not make my own, and make it do what I want? At first I just did everything at home, until someone asked me "what software is that?" I told him I wrote it. Then he asked me why not sell it? That was too much of a hassle, so I got the advice to just put it on GitHub and people will find it. And so I did.

Come up with something, start, test, test again, edit/change, and make it as I want it with the features I need. And here we are.

---

## 🚀 Featured Project

### ⚔️ ValkyrieSSH
> **Fast, cross-platform Rust + Tauri SSH client & server manager** — Desktop GUI + terminal TUI with live GPU/VRAM telemetry, split-pane terminals, dual-pane SFTP, zero-knowledge cloud sync, SOCKS5 tunnels, and zero telemetry.

[![Repo](https://img.shields.io/badge/Source-ValkyrieSSH-1e293b?style=flat-square&logo=github)](https://github.com/mwbreur/ValkyrieSSH)
[![Release](https://img.shields.io/github/v/release/mwbreur/ValkyrieSSH?style=flat-square&label=Release&color=2ea44f)](https://github.com/mwbreur/ValkyrieSSH/releases/latest)
[![Stars](https://img.shields.io/github/stars/mwbreur/ValkyrieSSH?style=flat-square&color=eab308)](https://github.com/mwbreur/ValkyrieSSH/stargazers)
[![Wiki](https://img.shields.io/badge/Wiki-Starting_Guide-6366f1?style=flat-square&logo=gitbook&logoColor=white)](https://github.com/mwbreur/ValkyrieSSH/wiki)
![Rust](https://img.shields.io/badge/Rust-Tauri_GUI_%2B_TUI-dea584?style=flat-square&logo=rust&logoColor=black)

- **Live Fleet Dashboard & Server Ops:** CPU/RAM/disk + live NVIDIA GPU/VRAM telemetry with custom per-host alert thresholds & `1h`/`24h`/`7d` charts, Docker/Podman manager, systemd & journal viewer, host groups & favorites, maintenance-mode alert suppression, opt-in session restore, multi-address failover, and CSV fleet-status export.
- **Split-Pane Terminals, SFTP & Tunnels:** WebGL-accelerated `1×1`–`2×2` split workspaces with `tmux` reconnect, minimum-columns auto-scaling & pinch-to-zoom, OSC 52 clipboard, saved font profiles & scrollback search, live streaming snippets with production safeguards, dual-pane SFTP with identity-bound resume ledger & recursive SHA-256 sync, and local (`-L`) + dynamic `SOCKS5` (`-D`) forwarding.
- **Zero-Knowledge Sync, Security & Compliance:** Local AES-256-GCM credential vault, optional E2E-encrypted Cloud Sync (**Valkyrie Cloud** backend with in-app token & `ETag`/`If-Match` optimistic concurrency, WebDAV, or Local), explicit SSH host-key verification, OpenSSH certs & 2FA, PuTTY `.ppk`/`.reg` import, Apache-2.0 `NOTICE` with in-app Licenses & Notices + `cargo-deny` CI gate, Portable Mode, i18n (`EN` / `中文`), WinGet `2.9.8` manifest, and an opt-in local AI troubleshooting assistant with secret redaction.

---

## 🧠 Open-Source AI & CUDA Contributions

### ⚡ ITERFORM / Limbo
> **From-scratch C++20/CUDA inference engine** for consumer GPUs — native quantized execution, 3-tier VRAM/RAM/disk expert caching, long-context serving, and verified speculative decoding. No external inference runtime.

[![Upstream](https://img.shields.io/badge/Upstream-ITERFORM%2FLimbo-7c3aed?style=flat-square&logo=github)](https://github.com/ITERFORM/Limbo)
[![Fork](https://img.shields.io/badge/Fork-mwbreur%2FLimbo-1e293b?style=flat-square&logo=github)](https://github.com/mwbreur/Limbo)
![C++20](https://img.shields.io/badge/C%2B%2B20-CUDA_12%2F13-76b900?style=flat-square&logo=nvidia&logoColor=white)
![Merged](https://img.shields.io/badge/Upstream_PRs-28_merged-2ea44f?style=flat-square&logo=github)

#### Latest Measured Results on My Systems (`qwen4exp`, 100K Q8 KV, `--kv-resident 16384` · `main` `f81e8d7` + PR `#62`)

| System | Hardware & Toolkit | Model & Tiering | Code Decode | Prose Decode | 31K Decode | 31K Prefill | Needle |
|---|---|---|---:|---:|---:|---:|:---:|
| **RTX 2080 8 GB** (`sm_75`) | i5-12400 (6c/12t) · PCIe Gen 3 x16 · CUDA 13.1 | `Qwen4-35B-A3B-GSQ-RCO-IQ3_XXS` (3,227 VRAM exp) | **75.2 tok/s** *(up from 53.5)* | **57.2–59.2 tok/s** *(up from 38.2)* | **50.2–51.0 tok/s** *(~2.0×)* | **1,347 tok/s** *(up from 911)* | **2/2 exact** |
| **GTX 1080 8 GB** (`sm_61`) | Xeon E5-2690 v4 (14c/28t) · CUDA 12.4 | `Qwen4-35B-A3B-GSQ-RCO-IQ2_S` (2,791 VRAM / 7,449 RAM) | **41.6–47.0 tok/s** *(up from 23.9)* | **33.0–37.0 tok/s** *(up from 20.9)* | **30.8–33.9 tok/s** *(+45%)* | **324 tok/s** *(up from 209)* | **2/2 exact** |

#### Apples-to-Apples 4-Engine Benchmark (RTX 2080 8 GB · `Qwen4-35B-A3B-GSQ-RCO-IQ3_XXS`, `100K` ctx)

| Engine | Version | VRAM | Prefill (`6K`) | Code | Prose | Needle `6K` (`tg`) |
|---|---|---:|---:|---:|---:|---:|
| **Strata** | `0.2.44` (ctl `0.1.96`, `r200`) | `7,592 MiB` | **1,932.4 t/s** | **106.3** | **110.7** | **103.3** ✅ |
| **Limbo** | `main` `f81e8d7` + `#62` (`limbo-fast`) | `7,528 MiB` | **1,359.8 t/s** *(2.05× llama.cpp)* | **60.4** | **67.0** | **63.7** ✅ |
| **`unsloth-llama.cpp`** | `b13656` (`-ncmoe 28 -t 8`) | `7,668 MiB` | `669.3 t/s` | `38.7` | `38.8` | `38.7` ✅ |
| **Stock `llama.cpp`** | `b13718` (`-ncmoe 28 -t 8`, CUDA 12.8) | `7,682 MiB` | `662.4 t/s` | `36.4` | `36.7` | `35.8` ✅ |

<details>
<summary><b>Key kernel &amp; pipeline wins measured across both boxes (Dec 2026)</b></summary>

- **Long-Context OOM Fix (PR #62, open & CI green):** Pre-checks free VRAM + clears sticky CUDA error in `hstage.ensure()`; verified **`18K–75K` 6/6 OK** on RTX 2080 (`7,722 / 8,192 MiB`, zero errors).
- **Split `gemm.cu` Compile Speedup (PR #63, open & CI green):** Splits `gemm.cu` (`42 MB` `.o` `sm_75` / `122 MB` `sm_61`) into 3 parallel TUs — CI CUDA compile dropped **`11m59s → 8m04s` (−33%)**.
- **Pascal `sm_61` MMA & Shared Memory (PR #42):** Forceinlined `emul_mma_s8/f16` + shared-addr `emul_ldsm_mat` + `BM=32` drove GTX 1080 `moe.gate_up` **2.48×**, `moe.down` **2.62×**, and 31K prefill `209.1 → 307.4 tok/s` (**+47%**; **324 tok/s** with Phase 2 tuning).
- **Turing `sm_70+` FP16 WMMA Tensor Cores (PR #50):** Unlocked Tensor Cores for BF16 & F32 prefill GEMMs (`moe.router` **2.67×**, `ple` **1.88×**), lifting clean RTX 2080 31K prefill `911.4 → 1,072.5 tok/s` (**+17.7%**).
- **`MT=1` Dense & Window Fragment GEMMs (PR #52, #55, #56):** 8-warp dispatch cut `w5 dense` short latency `22.20 → 14.0 ms` (**1.59×–1.71×**) and lifted RTX 2080 31K prefill to **1,156 tok/s** (and **1,347 tok/s** with PCIe Gen 3 + `PCIE_SHARE=0.70` + `PF=2`).
- **Fast `IQ1_S`–`IQ3_S` Expert GEMV Kernels (PR #35):** Raised fast-path coverage to **100%** of IQ down & **85–97.5%** gate/up layers; GTX 1080 `w5` `gpu_moe` plunged `53.7 → 12.3–15.4 ms` (**3.49×–4.37× faster**).
- **Host-Paged KV & Overlap (PR #33, #43):** `--kv-resident` frees ~0.9 GiB VRAM at 100K ctx for extra experts; persistent `HostKvStage` on `cstream` cut spilled 4K chunk stalls by **574–664 ms** (**+8.9–10.3%** 31K prefill).
- **FP32 Norms & QSA Sparse Attention (PR #34, #44–#49, #53–#54, #59):** Converted FP64 reductions to FP32 (`rmsnorm_k` **1.90×**), fused `hc_gate_mix_inject_q8_k`, and sped up `score_k` (**6.0×** per-4K slope), `select_k` (**−17 ms/4K**), and `attn_part_k` (`kPart=256`, **`−110 ms` `sparse`/33K**).
- **2 MiB Huge Pages for RAM Tier (PR #57):** Opt-in `LIMBO_Q4E_HUGEPAGE=1` cut Xeon E5-2690 v4 `w5 avg_stall` `11.74 → 9.19 ms` (**−21.7%**) and `avg_lane` `16.62 → 14.06 ms` (**−15.4%**).
- **Inception Agent Suite (3-seed):** **`3/3 ESCAPED` (`5.00/5` fragments)** on both RTX 2080 (**59.7 tg / 879.8 pp**) and GTX 1080 (**40.0 tg / 187.8 pp**).
- **Inkling-2-Mini (`UD-IQ4_XS` + DSpark, PR #26):** Adaptive draft cap + 4-step cooldown gate — RTX 2080 **17.97 tok/s** code / **21.44 tok/s** regime switch; GTX 1080 **10.50 tok/s** code / **11.74 tok/s** regime switch.

</details>

- **Pre-Ampere GPU Support:** Pascal (`sm_61`) & Turing (`sm_75`), CUDA 12.4/13.x compatibility, Turing `Q6_K` `BM=64` shared-memory fallback, built-in `blk.40` MTP drafting (`qwen4exp`), and end-to-end `presence_penalty`.

---

### 🧵 ITERFORM / Ariadne
> **Pure C++20 autonomous agent harness** built for real-world local inference, Mazemaker semantic memory, and TLS device gateways.

[![Upstream](https://img.shields.io/badge/Upstream-ITERFORM%2FAriadne-7c3aed?style=flat-square&logo=github)](https://github.com/ITERFORM/Ariadne)
[![Fork](https://img.shields.io/badge/Fork-mwbreur%2FAriadne-1e293b?style=flat-square&logo=github)](https://github.com/mwbreur/Ariadne)
![C++20](https://img.shields.io/badge/C%2B%2B20-TUI_%2B_Agent-00599c?style=flat-square&logo=cplusplus&logoColor=white)
![Merged](https://img.shields.io/badge/Upstream_PRs-3_merged-2ea44f?style=flat-square&logo=github)

- **Engine-Agnostic Model & Context Sync:** Auto-reads active model, quant, and context limits from `/props` and `/v1/models` with live tape sync and delegate child tape-window adjustments *(merged upstream)*.
- **Cross-Platform TUI Stability:** `wcwidth()` width handling, ECMA-48 BiDi mode, complex-script display guards for Windows SSH clients, and GCC 15 test fixes *(merged upstream)*.


### 🦀 Ariadne — Rust Rewrite
> **Native Rust implementation of the Ariadne agent harness** — a standalone host-side agent runtime designed to work with the existing Ariadne ecosystem rather than replacing its supporting services.

[![Source](https://img.shields.io/badge/Source-ariadne--rust--rewrite-1e293b?style=flat-square&logo=github)](https://github.com/mwbreur/ariadne-rust-rewrite)
[![Releases](https://img.shields.io/github/v/release/mwbreur/ariadne-rust-rewrite?style=flat-square&label=Release&color=2ea44f)](https://github.com/mwbreur/ariadne-rust-rewrite/releases/latest)
![Rust 2024](https://img.shields.io/badge/Rust-2024-dea584?style=flat-square&logo=rust&logoColor=black)

- **Native runtime & interfaces:** Single-binary Rust workspace with TUI, headless CLI and Web Mission Control, plus OpenAI-compatible inference transport.
- **Ariadne ecosystem integration:** Reuses the existing Limbo/Strata inference services, MazeMaker memory service, desktop daemon and MCP servers; no separate Python or Node runtime is required.
- **Execution, memory & operations:** Tool execution fabric with capability checks and durable journaling, external MazeMaker recall, cron, gateway, learning and developer tooling. Upstream parity is tracked explicitly against the original C++ implementation; compatibility-sensitive behavior is being verified rather than assumed.

**Relationship to the original:** [ITERFORM/Ariadne](https://github.com/ITERFORM/Ariadne) remains the upstream C++20 implementation. This repository is the Rust rewrite, intended to preserve the ecosystem's externally visible contracts while providing a native Rust host application. See its [parity matrix](https://github.com/mwbreur/ariadne-rust-rewrite/blob/main/docs/PARITY_MATRIX.md) for current status and known gaps.

---

---

## 🚀 Personal Projects

### 🎛️ NodeDeck
> **Self-hosted homelab control plane & dashboard** unifying local services, status cards, topology view, and built-in administration.

[![Repo](https://img.shields.io/badge/Source-NodeDeck-1e293b?style=flat-square&logo=github)](https://github.com/mwbreur/NodeDeck)
[![Release](https://img.shields.io/github/v/release/mwbreur/NodeDeck?style=flat-square&label=Release&color=2ea44f)](https://github.com/mwbreur/NodeDeck/releases/latest)
[![Live](https://img.shields.io/badge/Live-portal.mwbreur.eu-6366f1?style=flat-square&logo=cloudflare&logoColor=white)](https://mwbreur.github.io/NodeDeck/)
![Docker](https://img.shields.io/badge/Docker-Multi--Arch_GHCR-2496ed?style=flat-square&logo=docker&logoColor=white)

- **5-Theme Design System:** Full token-map theme picker (*Aurora Glass*, *Neo-Brutalist Press*, *Phosphor Terminal*, *Editorial Paper*, and *Synthwave Neon*) swapping surfaces, accents, radii, and fonts — with persistent effects toggle (`localStorage`) and `prefers-reduced-motion` support.
- **Modular & Hardened Backend (`v1.1.3`):** Per-namespace API routers (`server/routers/`), unified metrics/probe/capacity contracts, IP-pinned webhooks, CSP headers, admin-only proposal apply, and fail-closed checksummed backups with pre-restore snapshots.
- **Release Gate:** Automated lint + Vitest + Playwright smoke + static assertions before publishing multi-arch images to GHCR.

---

### 💎 NetPrism
> **Interactive cyber/glassmorphic 3D Homelab Network Map** — live topology editor, Uptime Kuma & SNMPv3 telemetry, 2D radar minimap, and optional Docker LAN auto-scanner.

[![Repo](https://img.shields.io/badge/Source-NetPrism-1e293b?style=flat-square&logo=github)](https://github.com/mwbreur/NetPrism)
[![Release](https://img.shields.io/github/v/release/mwbreur/NetPrism?style=flat-square&label=Release&color=2ea44f)](https://github.com/mwbreur/NetPrism/releases/latest)
[![Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-0ea5e9?style=flat-square&logo=vercel&logoColor=white)](https://mwbreur.github.io/NetPrism/)
![Three.js](https://img.shields.io/badge/Three.js-Vite-646cff?style=flat-square&logo=vite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Self--Hosted-2496ed?style=flat-square&logo=docker&logoColor=white)

- **3D Spatial Map & Hardware Zones:** Visualize modems, routers, switches, host clusters, and services with animated bi-directional traffic pulses, 3D status spotlight, camera bookmarks, popout card scaling, and 2D radar.
- **Live Telemetry & Alerts:** Edit infrastructure live, import/export `topology.json`, mount live service iframes on zoom (LOD), stream Uptime Kuma sparklines, read-only SNMPv3 monitoring, and optional telemetry history/alerts.
- **Hardened Self-Hosting (`v2.1.0`):** Static bundle or Docker Compose with SSRF-hardened Kuma/Glances proxies, bounded concurrency, LAN auto-discovery, and an approval-based AI setup assistant.

---

### 🔍 Network Scanner
> **Local-first desktop network inventory & monitoring app** built with Tauri 2, React 19, TypeScript, and a native Rust scanning engine.

[![Repo](https://img.shields.io/badge/Source-network--scanner--ui-1e293b?style=flat-square&logo=github)](https://github.com/mwbreur/network-scanner-ui)
[![Release](https://img.shields.io/github/v/release/mwbreur/network-scanner-ui?style=flat-square&label=Release&color=2ea44f)](https://github.com/mwbreur/network-scanner-ui/releases/latest)
[![Demo](https://img.shields.io/badge/Browser_Demo-GitHub_Pages-f59e0b?style=flat-square&logo=googlechrome&logoColor=white)](https://mwbreur.github.io/network-scanner-ui/)
![Tauri](https://img.shields.io/badge/Tauri_2-Rust_%2B_React_19-24c8db?style=flat-square&logo=tauri&logoColor=white)

- **Discovery & Intelligence:** IPv4 CIDR scanning, IPv6 neighbour-cache enriched discovery, opt-in SNMP inventory, service banners, MAC/OUI resolution, TLS certificate inspection, passive fingerprinting, and reverse DNS.
- **Admin Inventory & Monitoring (`v0.1.7`):** Admin-grade device table, layer-3 subnet topology view, immutable scan snapshots, appearance timelines, alert rules/channels, and diff reports.
- **Automation & Reports:** Advanced scan profiles, configurable recurring schedules, and CSV, JSON, and self-contained HTML exports (plus a simulated browser demo).

---

### 🎮 Command & Conquer: Generals — HTML5 Edition
> **Browser-based 3D RTS** inspired by *C&C: Generals / Zero Hour* — built with Three.js, Web Audio API, and PeerJS/WebRTC P2P multiplayer.

[![Repo](https://img.shields.io/badge/Source-cnc--generals--html5-1e293b?style=flat-square&logo=github)](https://github.com/mwbreur/cnc-generals-html5)
[![Live](https://img.shields.io/badge/Play_Now-GitHub_Pages-10b981?style=flat-square&logo=googlechrome&logoColor=white)](https://mwbreur.github.io/cnc-generals-html5/)
[![Stars](https://img.shields.io/github/stars/mwbreur/cnc-generals-html5?style=flat-square&color=eab308)](https://github.com/mwbreur/cnc-generals-html5/stargazers)
![Three.js](https://img.shields.io/badge/Three.js-WebGL-000000?style=flat-square&logo=threedotjs)
![WebRTC](https://img.shields.io/badge/PeerJS-WebRTC_P2P-333333?style=flat-square&logo=webrtc)

- **3 Playable Factions:** USA, China, and GLA with unique units, buildings, superweapons, upgrades, and Generals' Powers.
- **Custom 3D Pipeline:** W3D model/animation loader, faction house-color tinting, official skirmish maps, terrain elevation, bridges, and fog-of-war radar.
- **Skirmish AI & Performance:** Binary-heap A\* + string-pulling pathfinding, cached click-selection raycasts, idle trajectory skipping, faction audio warm-up/priority, and extended skirmish tests.

---

### 🧱 BlockCraft & 🛰️ CyberTracker

| Project | Stack | Highlights |
|---|---|---|
| [**BlockCraft**](https://github.com/mwbreur/blockcraft) | Three.js · Web Workers | Infinite procedural 3D voxel sandbox with resilient worker-pool chunk failure recovery & test harness. |
| [**CyberTracker**](https://github.com/mwbreur/CyberTracker) | Python · Networking | Network host tracker with MAC address monitoring, device fingerprinting, IP change detection, and subnet filtering. |

#### Also active (Dec 2026)

| Project | Stack | Highlights |
|---|---|---|
| [**Realtime Atlas**](https://github.com/mwbreur/realtime-atlas) | Node.js · HTML | Live inference telemetry bridge + interactive Qwen4 weight-tensor explorer for Strata, patched Limbo, and llama.cpp-family engines (zero-dependency Node). |
| [**basestack**](https://github.com/mwbreur/basestack) | Next.js 16 · TypeScript · SQLite | Self-hosted motorcycle dealership & workshop suite with WebAuthn passkeys, scheduling, and immutable .nl invoicing. |
| [**ariadne-rust-rewrite**](https://github.com/mwbreur/ariadne-rust-rewrite) | Rust | Native Rust implementation — see the dedicated Ariadne section above. |

---

## ⚙️ Systems & Tooling Forks

### 🛡️ Apsis
> **Policy-aware GitHub PR pre-review engine & read-only desktop console** combining deterministic checks, linting, optional LLM review, and a Tauri 2 + SvelteKit UI.

[![Repo](https://img.shields.io/badge/Source-apsis-1e293b?style=flat-square&logo=github)](https://github.com/mwbreur/apsis)
[![Release](https://img.shields.io/github/v/release/mwbreur/apsis?style=flat-square&label=Release&color=2ea44f)](https://github.com/mwbreur/apsis/releases/latest)
![MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)
![Python](https://img.shields.io/badge/Python-GitHub_Action-3776ab?style=flat-square&logo=python&logoColor=white)
![Tauri](https://img.shields.io/badge/Tauri_2-SvelteKit-ff3e00?style=flat-square&logo=svelte&logoColor=white)

- **Read-Only Desktop Console (`v0.0.14`):** Cursor-paginated PR browsing, pure saved views & lifecycle filters, dry-run `review`/`sweep` runner with curated engine-args dropdown, RBAC-gated exports, pinned policy imports, and fail-closed GitHub Enterprise host profiles.
- **Automated Pre-Review Engine:** Separates untrusted analysis from privileged feedback workflows with per-scan LLM budgets and provider health fallback.

| Fork / Repo | Stack | Purpose |
|---|---|---|
| [**mercury-hermes-rust-rewrite**](https://github.com/mwbreur/mercury-hermes-rust-rewrite) | Rust | Systems rewrite of the Hermes/Mercury agent platform. |
| [**JackrabbitDLM**](https://github.com/mwbreur/JackrabbitDLM) | Python | Zero-dependency distributed lock manager & Blind Vault state coordinator. |
| [**unsloth-benchmark-prompts**](https://github.com/mwbreur/unsloth-benchmark-prompts) | Markdown | Curated LLM benchmark prompts for 3D graphics, physics, and modular web apps. |

---

## 🛠️ Tech Stack

<div align="center">

![C++](https://img.shields.io/badge/C%2B%2B20-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![Tauri](https://img.shields.io/badge/Tauri_2-24C8DB?style=for-the-badge&logo=tauri&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

</div>

---

## 🌐 Live Infrastructure

| Service | Endpoint |
|---|---|
| **NodeDeck** | https://mwbreur.github.io/NodeDeck/ |
| **3D Network Topology (NetPrism)** | https://mwbreur.github.io/NetPrism/ |
| **Network Scanner Demo** | https://mwbreur.github.io/network-scanner-ui/ |
| **C&C: Generals HTML5** | https://mwbreur.github.io/cnc-generals-html5/ |
| **Mattermost** | https://chat.mwbreur.eu |

---

## 💛 Support my work

Everything here is built in my spare time and free to use. If a project of mine has been useful to you and you would like to chip in towards the time and hosting behind it, you can do so via [PayPal](https://paypal.me/MichielBreur) — entirely optional, and always appreciated.

<div align="center">
  <sub><i>Built &amp; self-hosted on local silicon — Systems · Networks · Local AI</i></sub>
</div>
