# NX-AI-Upscale — Switch Upscaling

> **Status: research / feasibility study (v0.1). No working NVIDIA AI Upscaling port exists in this repository.**

**NX-AI-Upscale** is an exploratory Nintendo Switch homebrew project investigating whether the **AI-enhanced upscaling technology used by NVIDIA Shield TV (2019)** can be studied and adapted for **Nintendo Switch Horizon OS**, particularly on Tegra X1 Mariko devices (Switch V2/OLED).

The primary goal is to **investigate reuse of the original NVIDIA algorithm**, rather than immediately substituting FSR, NIS, or a sharpening filter. Hardware similarity motivates the research; it **does not establish binary or driver compatibility**.

## Project idea

NVIDIA Shield TV (2019) supports AI-enhanced video upscaling on Tegra X1+. Nintendo Switch uses a related Tegra X1-family SoC with a Maxwell GPU. The research asks:

1. Where is Shield's upscaler implemented (userspace service/library, GPU kernels, firmware, or a combination)?
2. Which hardware engines and private driver interfaces does it need?
3. Can its **compute component** be isolated from Android's video pipeline and invoked under Horizon OS?
4. Can a frame be processed **without disrupting games, adding excessive latency, or exhausting memory/bandwidth**?
5. Is the legal redistribution of any extracted proprietary NVIDIA components possible? If not, can users bring their own binaries, or is an independent implementation required?

## Intended output pipeline (hypothesis, not implemented)

```text
Game / video frame (e.g. 540p or 720p)
             |
      Frame acquisition
             |
  Format conversion / synchronization
             |
  NVIDIA AI upscale compute kernel (if portable)
             |
      Output surface (e.g. 720p / 1080p)
             |
  Horizon compositor / scanout / HDMI
```

**Important:** Intercepting a final compositor buffer does not automatically change the console's video timing or enable 1080p output in handheld mode. Docked and handheld output paths must be studied separately. A per-game renderer integration may be necessary.

## Scope

- **Target:** original Nintendo Switch family running Horizon OS; begin with **Mariko (V2/OLED)** as the primary research target; assess Erista separately.
- **Runtime candidates:** Atmosphère sysmodule, patched graphics service, injected process component, or a conventional homebrew proof of concept. **No architecture is chosen yet.**
- **Research platforms:** publicly available Shield TV 2019 firmware/source releases, legally obtained device binaries, existing Switch homebrew documentation.
- **Initial success criterion:** establish where the upscaler runs and demonstrate one offline/reference frame being transformed on compatible hardware; **not** yet a global game filter.
- **Longer-term goal:** optional real-time upscaling with measured frame-time, image-quality, memory and power impact.

## Non-goals and constraints

- No claim that Switch has CUDA, Android NVIDIA driver ABI, or Shield's proprietary inference runtime exposed by Horizon OS.
- No claim that Shield's AI network executes on the VIC, GPU or CPU until measured or established from evidence.
- No promise of DLSS compatibility (the Switch's Maxwell GPU has no Tensor cores).
- No proprietary firmware, weights, libraries, keys or copyrighted game assets committed to this repository.
- No hardware safety or overclock assumptions; use conservative clocks for benchmarks.
- This project is **not affiliated with or endorsed by Nintendo or NVIDIA**.

## Research roadmap

The detailed, testable plan is in **[docs/RESEARCH_PLAN.md](docs/RESEARCH_PLAN.md)**. Record evidence in **[docs/FINDINGS.md](docs/FINDINGS.md)**. The initial architecture and feasibility gates are documented in **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)**.

### Milestones

| Stage | Deliverable | Exit condition |
| --- | --- | --- |
| R0 — Baseline | Source/device inventory, test matrix, reproducible logs | Models/firmware/OS versions recorded |
| R1 — Shield analysis | Candidate binary map and dependency graph | Implementation boundary and likely compute engine identified |
| R2 — Horizon analysis | Graphics/IPC/memory/driver capability map | Viable frame-access and execution path described |
| R3 — Isolated proof of concept | One image processed on Switch (or documented blocker) | Output correctness and performance measured |
| R4 — Real-time prototype | Controlled 720p→1080p experiment | FPS, latency, thermal and memory data collected |
| R5 — Integration decision | Safe packaging concept and legal review | Go/no-go on a global sysmodule |

## First tasks

See [research issues](https://github.com/Serjio193/NX-AI-Upscale/issues) and the roadmap. The first priority is **identifying Shield's actual implementation and dependencies**, *not* coding a framebuffer hook prematurely.

## Language

Project notes are in Russian; technical identifiers and file names are in English. Contributions with reproducible evidence are welcome.
