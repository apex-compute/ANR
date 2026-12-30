<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/apex-logo-white.svg">
    <img alt="Apex Compute" src="assets/apex-logo-black.svg" width="220">
  </picture>
</p>

# Apex Neural Rendering (ANR)

[Apex Neural Rendering](https://apexcompute.com/neural-rendering) by [Apex Compute](https://apexcompute.com).

ANR brings real-time neural upscaling, ray-tracing denoising, and frame generation across DirectX 12, Vulkan, and Metal on NVIDIA, AMD, Intel, and Apple Silicon GPUs.

- ANR Super Resolution (SR): Drop-in neural upscaling across every quality mode, from native resolution (DLAA) through Ultra Performance and dynamic resolution.
- ANR Ray Reconstruction (RR): Drop-in neural denoising and upscaling for ray-traced and path-traced scenes.
- ANR Frame Generation (FG): Neural frame generation with HUD preservation and multi-frame multipliers.
- ANR SDK: Native C and C++ SDK for integrating SR, RR, and FG directly into game engines and custom rendering engines using standard rendering buffers across DirectX 12, Vulkan, and Metal on NVIDIA, AMD, Intel, and Apple Silicon.
- ANR ReLight: In development.

## Downloads

Download packages from [Releases](https://github.com/apex-compute/ANR/releases). All three game packages include Super Resolution, Ray Reconstruction, and Frame Generation together:

- `anr-0.2.0-standalone.zip` (Recommended): All-in-one drop-in for DLSS-enabled games; nothing else required.
- `anr-0.2.0-optiscaler-full.zip`: All-in-one bundle with [OptiScaler](https://github.com/optiscaler/OptiScaler) preconfigured. Use on AMD or Intel GPUs, or in games that need OptiScaler to expose DLSS inputs.
- `anr-0.2.0-optiscaler-addon.zip`: Only the ANR plugin files, for adding ANR to an existing OptiScaler setup without overwriting your config.
- `anr-sdk-windows-x64-0.2.0.zip`: ANR SDK for Windows x64 engines and integrations.

Single-player and offline games only.

## Installation

1. Close the game and extract the package you downloaded.
2. Run the installer with the folder containing the game's `.exe`:
   - Windows: `install.cmd`
   - Linux and Steam Deck (Proton): `sh install.sh "<game folder>"`, then set the game's Steam launch options to the line the installer prints.
3. Launch the game and enable DLSS Super Resolution, Ray Reconstruction, or Frame Generation in the graphics menu.

To uninstall, close the game and run `uninstall.cmd` (Windows) or `sh uninstall.sh "<game folder>"` (Linux/Proton).

### In-game controls

- `F6`: Start or stop a lossless `nr-record` stream.
- `F7`: Capture an 8-frame lossless burst.
- `F11`: Hide or show the status HUD.
- `Insert` (OptiScaler packages): Open the OptiScaler menu.

## Supported platforms

- Graphics APIs: DirectX 12, Vulkan, and Metal
- GPUs: NVIDIA GeForce RTX 20/30/40/50 and GTX 16 series, AMD Radeon RX 5000/6000/7000/9000 series, Steam Deck and RDNA APUs, Intel Arc and Core Ultra, and Apple Silicon
- Game packages run on Windows 10 and 11, and on Linux and SteamOS via Proton

## Recording and comparison (nr-record)

This repository includes the open-source `nr-record` capture, replay, and comparison viewer tools for comparing neural upscaling, denoising, and frame generation outputs side by side on identical game inputs.

Press `F6` in a supported game to start or stop a lossless recording, or `F7` for an 8-frame burst. Recordings are saved to `%LOCALAPPDATA%\nr-record\` on Windows or `~/.local/share/nr-record/` on Linux/Proton.

Documentation:
- [Recording](record/README.md)
- [Format](record/FORMAT.md)
- [Replay and videos](record/replay/README.md)
- [Comparison viewer](renderer/README.md)

Build from source: `bazel build //record:nr-record //record/replay:nr-video //renderer`.

## Feedback, issues, and contact

- Report bugs or share results on [GitHub Issues](https://github.com/apex-compute/ANR/issues/new/choose). When reporting an issue, include the game, GPU and driver version, operating system, graphics settings, what you observed, and the newest log file from the ANR install folder.
- For ANR SDK integration, partnerships, or inquiries, contact selim@apexcompute.com.

OptiScaler is licensed under GPL-3.0; its source is available at [optiscaler/OptiScaler](https://github.com/optiscaler/OptiScaler).

## Citation

```bibtex
@software{apex_neural_rendering,
  author = {{Apex Compute}},
  title  = {Apex Neural Rendering (ANR)},
  year   = {2026},
  url    = {https://github.com/apex-compute/ANR},
  note   = {https://apexcompute.com/neural-rendering}
}
```
