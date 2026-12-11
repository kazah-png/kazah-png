<div align="center">

# kazah

<sub>systems programming &nbsp;·&nbsp; c / c++ / c# &nbsp;·&nbsp; rust &nbsp;·&nbsp; go &nbsp;·&nbsp; formal methods</sub>

<br>

Native Windows software, low-level systems, reverse engineering.<br>
Lately: proofs in Agda and Lean 4.

<br>

<img src="https://img.shields.io/github/stars/kazah-png?style=flat-square&label=stars&labelColor=0d0d0d&color=262626" />
<img src="https://img.shields.io/github/followers/kazah-png?style=flat-square&label=followers&labelColor=0d0d0d&color=262626&logo=github&logoColor=white" />
<img src="https://img.shields.io/github/stars/nyxos-dev?style=flat-square&label=nyxos-dev&labelColor=0d0d0d&color=262626" />
<img src="https://img.shields.io/badge/repos-17-262626?style=flat-square&labelColor=0d0d0d" />

</div>

---

### stack

<p>
<img src="https://img.shields.io/badge/C-111111?style=flat-square&logo=c&logoColor=white" />
<img src="https://img.shields.io/badge/C++-111111?style=flat-square&logo=cplusplus&logoColor=white" />
<img src="https://img.shields.io/badge/C%23-111111?style=flat-square&logo=dotnet&logoColor=white" />
<img src="https://img.shields.io/badge/Rust-111111?style=flat-square&logo=rust&logoColor=white" />
<img src="https://img.shields.io/badge/Go-111111?style=flat-square&logo=go&logoColor=white" />
<img src="https://img.shields.io/badge/Python-111111?style=flat-square&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/Julia-111111?style=flat-square&logo=julia&logoColor=white" />
<img src="https://img.shields.io/badge/Elixir-111111?style=flat-square&logo=elixir&logoColor=white" />
<img src="https://img.shields.io/badge/Agda-111111?style=flat-square" />
<img src="https://img.shields.io/badge/Lean_4-111111?style=flat-square" />
<br>
<img src="https://img.shields.io/badge/x86--64-111111?style=flat-square&logo=intel&logoColor=white" />
<img src="https://img.shields.io/badge/NASM-111111?style=flat-square" />
<img src="https://img.shields.io/badge/CUDA-111111?style=flat-square&logo=nvidia&logoColor=white" />
<img src="https://img.shields.io/badge/PyTorch-111111?style=flat-square&logo=pytorch&logoColor=white" />
<img src="https://img.shields.io/badge/WGSL-111111?style=flat-square&logo=wgpu&logoColor=white" />
<img src="https://img.shields.io/badge/CMake-111111?style=flat-square&logo=cmake&logoColor=white" />
<br>
<img src="https://img.shields.io/badge/Windows-111111?style=flat-square" />
<img src="https://img.shields.io/badge/Linux-111111?style=flat-square&logo=linux&logoColor=white" />
<img src="https://img.shields.io/badge/Git-111111?style=flat-square&logo=git&logoColor=white" />
<img src="https://img.shields.io/badge/GitHub_Actions-111111?style=flat-square&logo=githubactions&logoColor=white" />
<img src="https://img.shields.io/badge/Docker-111111?style=flat-square&logo=docker&logoColor=white" />
</p>

---

### 01 · core

| repo | stack | what |
| :-- | :-- | :-- |
| **[aegis-vmm](https://github.com/kazah-png/aegis-vmm)** | `C17` `NASM` `Lean 4` | Type-1 x86-64 micro-hypervisor on Intel VT-x, 4-level EPT. Zero-sorry isolation proof. |
| **[sigma-infinity](https://github.com/kazah-png/sigma-infinity)** | `Agda` | Σ∞ — ordinals, oracle / ITTM / BSS machines. 27 modules, no postulates. |
| **[athanor](https://github.com/kazah-png/athanor)** | `Rust` `Lean 4` | Conjecture generation, counterexample search, bounded proofs. Kernel as trust boundary. |
| **[lattice-stark](https://github.com/kazah-png/lattice-stark)** | `Rust` | `no_std`, zero deps: ML-KEM-768, ML-DSA-65, zk-STARK over Goldilocks. |
| **[beam-bft](https://github.com/kazah-png/beam-bft)** | `Elixir` | BFT consensus, delta-state CRDTs, deterministic chaos + Knossos verifier. |

### 02 · compute

| repo | stack | what |
| :-- | :-- | :-- |
| **[prometheus-60b](https://github.com/kazah-png/prometheus-60b)** | `Python` `CUDA` `C++20` | 60.47B / 3.51B-active sparse MoE coding engine. GRPO, GGUF runtime, VRAM expert offload. |
| **[HELIOS-RT](https://github.com/kazah-png/HELIOS-RT)** | `Rust` `WGSL` | Spectral Monte-Carlo path tracer coupled to a real-time Navier-Stokes solver. |
| **[resonance-fdtd](https://github.com/kazah-png/resonance-fdtd)** | `C++20` | FDTD acoustic solver + 16-voice physical-modelling synth. AVX2/NEON, lock-free audio. |
| **[kinetix-slam](https://github.com/kazah-png/kinetix-slam)** | `Julia` | Lie-group VIO factor-graph SLAM + 6-DoF iLQR MPC, from scratch. |
| **[foldx-md](https://github.com/kazah-png/foldx-md)** | `Rust` | All-atom MD + replica-exchange folding: AMBER-style FF, RATTLE, Kabsch, DSSP. |

### 03 · windows

| repo | stack | what |
| :-- | :-- | :-- |
| **[RETSAR](https://github.com/kazah-png/RETSAR)** | `C++17` | Independent desktops on shared hardware. Native console, child-session preview. |
| **[RedSquad](https://github.com/kazah-png/RedSquad)** | `Go` | Agentic red team: capability escalation, RoE gate, SSE dashboard, SQLite history. |
| **[xpider](https://github.com/kazah-png/xpider)** | `Python` | Experimental x86-64 / PE research runtime for self-authored binaries. |
| **[PG2Mod](https://github.com/kazah-png/PG2Mod)** | `C++` `C#` | Read-only ESP feasibility study. Archived 2026-12. |

### 04 · nyxos-dev

**NyxOS** — a freestanding x86-64 operating system, rebuilt from scratch in 17 languages.

| repo | stack | what |
| :-- | :-- | :-- |
| **[nyx-os](https://github.com/nyxos-dev/nyx-os)** | `C` | Reference kernel: higher-half, multitasking, GUI compositor, TCP/IP, EXT2, ELF userspace. |
| **[hemera](https://github.com/nyxos-dev/hemera)** | `C` | Compositor — the windowed purple night-themed desktop, drawn from scratch. |
| **[erebus](https://github.com/nyxos-dev/erebus)** | `C` | Terminal, hosting the `nyxsh` shell. |
| **[selene](https://github.com/nyxos-dev/selene)** | `C` | Browser: HTTP/HTTPS over a from-scratch TLS stack. |
| **[mnemosyne](https://github.com/nyxos-dev/mnemosyne)** | `C` | Text editor. |
| **[oneiros](https://github.com/nyxos-dev/oneiros)** | `C` | Generative neural net trained on its own source, running inside the OS. |
| **[ports](https://github.com/nyxos-dev/ports)** | `C` | `xbm` package tree — programs compiled in-OS by its own `cc`. |

<sub>**rebuilds**</sub>
[rust](https://github.com/nyxos-dev/NyxOS-Rust) · [c++](https://github.com/nyxos-dev/NyxOS-Cpp) · [zig](https://github.com/nyxos-dev/NyxOS-Zig) · [d](https://github.com/nyxos-dev/NyxOS-D) · [nim](https://github.com/nyxos-dev/NyxOS-Nim) · [go](https://github.com/nyxos-dev/NyxOS-Go) · [ada](https://github.com/nyxos-dev/NyxOS-Ada) · [asm](https://github.com/nyxos-dev/NyxOS-Asm) · [odin](https://github.com/nyxos-dev/NyxOS-Odin) · [hare](https://github.com/nyxos-dev/NyxOS-Hare) · [lisp](https://github.com/nyxos-dev/NyxOS-Lisp) · [swift](https://github.com/nyxos-dev/NyxOS-Swift) · [c#](https://github.com/nyxos-dev/NyxOS-CSharp) · [ocaml](https://github.com/nyxos-dev/NyxOS-OCaml) · [haskell](https://github.com/nyxos-dev/NyxOS-Haskell) · [pascal](https://github.com/nyxos-dev/NyxOS-Pascal) · [cobol](https://github.com/nyxos-dev/NyxOS-COBOL)

### 05 · zzen-automation

| repo | stack | what |
| :-- | :-- | :-- |
| **[Zzen](https://github.com/zzen-automation/Zzen)** | `C++` | Chronicle farming companion for Inazuma Eleven: Victory Road. |
| **[R-Zzen](https://github.com/zzen-automation/R-Zzen)** | `C++` | Visual automation for Roblox: Army Commander Tycoon. |

### 06 · private

`Mir4Base` &nbsp;·&nbsp; `worldwidebrief-automation`

---

<div align="center">
<sub>c · c++ · c# nerd</sub>
</div>

<!--
optional components — uncomment when you want them

stats card
<img height="150" src="https://github-readme-stats.vercel.app/api?username=kazah-png&hide_title=true&hide_border=true&show_icons=true&bg_color=00000000&text_color=8a8a8a&icon_color=8a8a8a&include_all_commits=true&count_private=true" />
top languages
<img height="150" src="https://github-readme-stats.vercel.app/api/top-langs/?username=kazah-png&layout=compact&hide_title=true&hide_border=true&bg_color=00000000&text_color=8a8a8a&langs_count=8" />
streak
<img src="https://streak-stats.demolab.com/?user=kazah-png&hide_border=true&background=00000000&ring=8a8a8a&fire=8a8a8a&currStreakLabel=8a8a8a&sideLabels=8a8a8a&dates=6a6a6a&currStreakNum=8a8a8a&sideNums=8a8a8a" />
activity
<img src="https://github-readme-activity-graph.vercel.app/graph?username=kazah-png&bg_color=00000000&color=8a8a8a&line=8a8a8a&point=ffffff&hide_border=true" />
-->
