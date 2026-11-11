# DAVA Space Studio

A desktop studio for procedural black holes, ringed planets and spiral galaxies. The binary-eye animation is a separate terminal mode.

## Linux

From this directory:

```bash
bash run_linux.sh
```

Use Python 3.10–3.13; 3.12 is recommended. The first launch installs pygame-ce and NumPy into `.venv/`; later launches can run offline.

On Debian/Kali/Ubuntu, missing prerequisites can be installed with:

```bash
sudo apt update
sudo apt install python3 python3-venv
bash run_linux.sh
```

## Windows

Install Python 3.12 with **Add python.exe to PATH** enabled, then open `run_windows.bat`. The first launch installs dependencies.

Build with `build_windows.bat`; the result is `dist/DAVA_Space_Studio.exe`. The built x64 application does not require a separate Python installation on its target computer.

## Controls

| Input | Action |
| --- | --- |
| Space | Pause/resume |
| 1 / 2 / 3 | Select scene |
| Mouse drag | Rotate and tilt |
| Mouse wheel | Zoom |
| C / G | Color / lighting |
| S / T | PNG / TXT export |
| Tab | Toggle clean view |
| R | Reset |
| F11 | Fullscreen |
| H / F1 | Help |
| Esc | Back; close in normal window mode |

Exports are normally written to `Pictures/DAVA Space Studio`, respecting XDG Pictures on Linux. The help window displays the exact location.

Settings live in `~/.config/DavaSpaceStudio/settings.json` on Linux and `%LOCALAPPDATA%\DavaSpaceStudio\settings.json` on Windows. Use `--fresh` to start with default settings.

## Build and test

Linux build: `bash build_linux.sh` → `dist/DAVA_Space_Studio.run`.

```bash
python -m pip install -r requirements.txt
python -m unittest discover -s tests -v
python main.py --headless --fresh --frames 3 --screenshot preview.png
python main.py --scene 2
python main.py --version
```

The root build workflow produces separate Linux and Windows artifacts. A Linux executable is not universal across all distributions, C libraries or CPU architectures. For a GLIBC mismatch, run from Python source or rebuild on your target system.

Earlier Linux tests used offscreen execution. Native Windows behavior requires separate verification. The visuals are artistic interpretations.

[License notices](THIRD_PARTY.md) · [Project overview](../README.md)
