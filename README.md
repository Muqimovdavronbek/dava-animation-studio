# DAVA Animation Studio

**A binary eye in your terminal. Procedural space scenes in your browser and on your desktop.**

![Binary eye animation](docs/images/terminal-eye.gif)

## Choose a mode

| Mode | Experience | Start |
| --- | --- | --- |
| Terminal | Eye animation made entirely of 0s, 1s and spaces | `python3 run.py terminal` |
| Web | Black hole, ringed planet and galaxy rendered with Canvas | `python3 run.py web` |
| Desktop | Interactive pygame studio with PNG/TXT export | `python3 run.py desktop` |

## Quick start

```bash
git clone https://github.com/Muqimovdavronbek/dava-animation-studio.git
cd dava-animation-studio
python3 run.py terminal
```

The terminal mode needs Python 3.9+ and no extra packages. On Windows use `py` instead of `python3`.

| Key | Action |
| --- | --- |
| Space | Pause/resume |
| C | Change color |
| + / - | Scale |
| ] / [ | Speed up/slow down |
| R | Reset |
| Q / Esc / Ctrl+C | Exit |

## Web and desktop

For web mode, run `python3 run.py web` and open `http://127.0.0.1:8080`. The web application uses local assets and Canvas; it can be hosted as a static site from `web/`.

![Desktop studio](docs/images/desktop-studio.png)

Desktop mode needs Python 3.10–3.13; 3.12 is recommended. Its first launch installs pygame-ce and NumPy into `desktop/.venv`. [Desktop setup and controls](desktop/README.md).

| Ringed planet | Spiral galaxy |
| --- | --- |
| ![Planet](docs/images/saturn.png) | ![Galaxy](docs/images/galaxy.png) |

## Build

Linux: `cd desktop && bash build_linux.sh`.

Windows: open `desktop/build_windows.bat`.

Outputs are `desktop/dist/DAVA_Space_Studio.run` and `desktop/dist/DAVA_Space_Studio.exe`. Each platform's executable must be built on that platform. The existing [build workflow](.github/workflows/build.yml) also produces downloadable artifacts.

## Tests

```bash
python3 -m unittest discover -s terminal/tests -v
python3 scripts/check_web.py
```

Desktop tests: install `desktop/requirements.txt`, enter `desktop/`, then run `python3 -m unittest discover -s tests -v`.

## License

Application code and generated previews: [MIT](LICENSE). Fonts and libraries retain their [license notices](desktop/THIRD_PARTY.md). These scenes are artistic visualizations.
