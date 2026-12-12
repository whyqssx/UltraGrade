# UltraGrade

UltraGrade is a color grading plugin for Adobe After Effects. It includes primaries, color wheels, RGB and selective curves, Color Warper, midtone detail, and grain.

## Effect Controls

Set **Working space** to **Auto (Project)** to use the project's working color space. Adjust exposure, white balance, contrast, and saturation in **Color → Primaries**. Find **Detail** and **Grain** under **Creative**.

<img src="assets/ultragrade-primaries.png" width="400" alt="UltraGrade in After Effects showing Auto (Project), Primaries, and Creative">

## Download 0.6.4

[Download the macOS and Windows ZIP](https://github.com/whyqssx/UltraGrade/releases/download/v0.6.4/UltraGrade-0.6.4-macOS-Windows.zip) · [SHA-256 checksum](https://github.com/whyqssx/UltraGrade/releases/download/v0.6.4/UltraGrade-0.6.4-macOS-Windows.zip.sha256)

| Platform | Included build |
| --- | --- |
| macOS 14+ on Apple Silicon | Metal with CPU fallback |
| Windows x64 with NVIDIA Blackwell (SM 12.0) | Experimental CUDA build with integrated CPU fallback |

## Installation

Quit After Effects and extract the ZIP. Replace any previous UltraGrade or ACES Grade installation so After Effects loads a single copy.

- **macOS.** Copy `macos-arm64/ACESGrade.plugin` to `~/Library/Application Support/Adobe/Common/Plug-ins/7.0/MediaCore/ACESGrade/`. The bundle is ad hoc signed. Apple notarization is pending.
- **Windows.** Copy `windows-x64/cuda-preview/UltraGrade.aex` to `C:\Program Files\Adobe\Common\Plug-ins\7.0\MediaCore\UltraGrade\`. Windows may ask for administrator permission.

Reopen After Effects and select **Effect → Color Correction → UltraGrade**.

## Validation

The macOS build passed the native host tests and GPU tests on Apple M4 Pro. The Windows CUDA build passed six native Windows test suites covering the core and plugin host. Validation of these packaged builds in After Effects is pending.
