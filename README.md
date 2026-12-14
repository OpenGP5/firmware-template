<h1 align="center">My Effect</h1>

<p align="center"><b>A firmware for the Valeton GP-5, built with <a href="https://github.com/OpenGP5/OpenGP5">OpenGP5</a>.</b></p>

<p align="center">
  <img alt="Version 0.1.0" src="https://img.shields.io/badge/version-0.1.0-3cc0c1?style=flat-square">
  <a href="https://github.com/OpenGP5/OpenGP5"><img alt="Built on OpenGP5 1.1.0" src="https://img.shields.io/badge/built%20on-OpenGP5%201.1.0-5b6b7b?style=flat-square"></a>
  <a href="LICENSE"><img alt="Licence: MIT-0" src="https://img.shields.io/badge/licence-MIT--0-3ee8b5?style=flat-square"></a>
</p>

---

> [!TIP]
> This repository is a template. It contains an overdrive with drive, tone, level and four presets, and workflows for
> builds, tests and releases. Replace this README's title, description and badges in your copy.

## Getting started

1. Click **Use this template** (top of the page on GitHub) and create your repository.
2. Edit `firmware.json`: set `id`, `name`, `author`, `url` and `description`. The `id` is lowercase. It identifies the
   firmware's storage on the pedal. Do not change it after a release.
3. Build the firmware:
   - **In the browser:** choose **Code › Codespaces › Create codespace**. The first setup takes a few minutes. Then
     run `./test.sh` and `./build.sh` in the terminal.
   - **On your computer** ([requirements](https://opengp5.github.io/docs/platform/setup/)):
     ```bash
     git clone --recursive <your repository>
     cd <your repository>
     opengp5/release/setup-toolchain.sh      # once: installs both compilers (~190 MB)
     ./test.sh                               # runs the simulator; output in build/sim/
     ./build.sh                              # -> build/GP-5_<id>.bin
     ```
4. Flash `build/GP-5_<id>.bin` with [OpenGP5 Launchpad](https://github.com/OpenGP5/Launchpad), the
   [web flasher](https://opengp5.github.io/flasher/) or `python3 opengp5/tools/gp5tool.py flash <file> --sections all`.
   Read [Before you flash](https://opengp5.github.io/docs/get-started/safety/) first.

GitHub Actions builds and tests each push (`.github/workflows/build.yml`). The image and the simulator's screens are in
the run's **Artifacts**. Pushing a tag such as `v1.0.0` publishes a release with the image.

To list the firmware in Launchpad and the web flasher, add it to
[OpenGP5's catalog](https://github.com/OpenGP5/OpenGP5/blob/main/catalog/README.md). A listing also reserves the `id`. It
can be added before the first release.

## Controls

<p align="center"><img src="docs/screen.webp" alt="The settings page with DRIVE, TONE, LEVEL and PRESET" width="400"></p>

| Control | Function |
|---|---|
| **Turn PARA** | Select a row: DRIVE, TONE, LEVEL or PRESET |
| **Click PARA** | Adjust the row. Turn to change the value, click again to finish |
| **Hold PARA** | Save to the preset shown |
| **Foot switch** | Tap: turn the effect on or off |
| **Hold the foot switch** (0.8 s) | Open the tuner. Press the foot switch or PARA to close it |
| **Volume knob** | Output level |

## Source files

| File | Contents |
|---|---|
| `firmware.json` | The [manifest](https://opengp5.github.io/docs/platform/api/#firmwarejson) |
| `params.h` | The [settings](https://opengp5.github.io/docs/platform/params/) |
| `dsp/firmware.h` | The audio processing on the DSP. `fw_process()` receives 64 samples per call |
| `nds32/firmware.c` | The controls and the screen, on the control processor, with the [UI kit](https://opengp5.github.io/docs/platform/ui/) |
| `test/controls.txt` | The controls `./test.sh` uses in the [simulator](https://opengp5.github.io/docs/platform/simulator/) |
| `opengp5/` | The platform, a git submodule pinned to a release. Update it with `git -C opengp5 checkout <tag>` |

See also: [Your first effect](https://opengp5.github.io/docs/platform/first-effect/),
[API reference](https://opengp5.github.io/docs/platform/api/).

## Licence

MIT No Attribution (`LICENSE`). A firmware made from the template can use any licence. Set its name in `firmware.json`.

Not affiliated with or endorsed by Valeton. "Valeton" and "GP-5" are Valeton's trademarks.
