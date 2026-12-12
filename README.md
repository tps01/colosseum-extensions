# Colosseum Extensions

[![CI](https://github.com/tps01/colosseum-extensions/actions/workflows/ci.yml/badge.svg?branch=develop&event=pull_request)](https://github.com/tps01/colosseum-extensions/actions/workflows/ci.yml?query=branch%3Adevelop)

Optional extensions for Colosseum. The `colosseum_extensions.ui` subpackage
provides the Qt desktop runner and inspector. It is distinct from the
`colosseum-gui` automation plugin (`col.gui.*`).

Docs: <https://tps01.github.io/colosseum-extensions/>

## Requirements

Python 3.10+ and `colosseum-core` 0.18.15 or newer (within the 0.18 series), in
the same virtual environment. A display is required for normal use (or
`QT_QPA_PLATFORM=offscreen` for headless smoke only).

## Install

From a GitHub Release wheel (`<version>` is the version number in the
filename), or for development:

```sh
python -m pip install "./colosseum_extensions-<version>-py3-none-any.whl"
# or
python -m pip install -r requirements.txt
```

## Launch

From an environment that already has `colosseum-core`:

```sh
colosseum --gui
# or
colosseum-extensions
python -m colosseum_extensions.ui
```

Core alone returns an installation diagnostic for `--gui` until this package is
installed. Qt dependency pins stay in `pyproject.toml` (do not loosen casually).

## Using the window

Pick a test script or suite, choose config and metadata paths as needed, and
start a run. The window streams the log and links to the output folder under
`outputs/`. Detailed evidence remains in `execution.sqlite` and the generated
summaries.

**Stop** cancels the active run with result `INCOMPLETE` and skips pending suite
slots, including scripted teardown. A graceful stop saves that Incomplete
result. If the runner still has not exited after five seconds, the desktop
force-stops it and artifacts may be partial.

## Offline bundles

Release tags (`v*`) publish sdist/wheel and multi-platform offline houses via
GitHub Actions. Extract the archive for your OS/Python, run `install.bat` /
`install.sh`, then `start_gui.bat` / `start_gui.sh`. See the
[offline bundles](https://tps01.github.io/colosseum-extensions/guides/offline_bundles.html)
guide. Maintainer build commands are in Development on that site.

## Develop

```sh
python -m pytest
python -m ruff check colosseum_extensions
python scripts/build_pages.py
```
