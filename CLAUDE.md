# CLAUDE.md — Wow-Screen-Reader

This file provides guidance for AI assistants working in this repository.

## Project Overview

**Wow-Screen-Reader** is a small Python toolkit of standalone scripts for WoW (World of Warcraft) desktop monitoring and interaction. The project contains three independent scripts — there is no shared module, framework, or entry point tying them together.

## Repository Structure

```
Wow-Screen-Reader/
├── Mousemover.py    # Automated smooth mouse movement across the primary monitor
├── Screengrab.py    # Screen capture of a 400px-wide left-side region, saved to Desktop
├── Overlay.py       # Transparent always-on-top tkinter overlay with a red circle indicator
└── CLAUDE.md        # This file
```

No build system, package manager, test suite, or CI/CD configuration exists.

## Tech Stack

| Dependency      | Purpose                                      |
|-----------------|----------------------------------------------|
| `pynput`        | Mouse controller (position read/write)       |
| `mss`           | Monitor dimension detection, screen capture  |
| `opencv-python` | Image processing, windowed display, file I/O |
| `numpy`         | Array conversion for mss screen buffers      |
| `tkinter`       | Standard-library GUI for the overlay window  |

All dependencies must be installed manually — there is no `requirements.txt`.

**Suggested install:**
```bash
pip install pynput mss opencv-python numpy
# tkinter ships with most Python distributions
```

## Script Reference

### Mousemover.py

Moves the mouse cursor smoothly from its current position to a random location on the primary monitor, repeating indefinitely.

- Reads primary monitor dimensions via `mss.monitors[1]`
- Animates movement one pixel per step with `time.sleep(0.0001)` between steps
- Pauses 0.1 s after reaching each destination before picking the next
- Runs forever — terminate with `Ctrl+C`
- `Button` is imported but unused

### Screengrab.py

Captures and displays the leftmost 400 pixels of the primary monitor in a floating always-on-top window.

- Target framerate: 60 fps (`delay = 1/60`)
  - The comment on line 59 says "~10 fps" but the code runs at 60 fps — this is a documentation inconsistency in the source
- Saves a PNG to `~/Desktop/screenshots/screenshot_<unix_timestamp>.png` every 5 seconds (directory is auto-created)
- Press `q` to exit cleanly; `cv2.destroyAllWindows()` runs in `finally`
- Color pipeline: BGRA (mss) → BGR (OpenCV) via `cv2.cvtColor`

### Overlay.py

Renders a semi-transparent borderless window containing a red circle, always on top of other windows.

- Window: 100×100 px at screen position (500, 300)
- Alpha: 0.6 (60% opaque)
- Transparency technique: `-transparentcolor white` removes the white canvas background
- Circle: `create_oval(10, 10, 90, 90)` — 80×80 px red oval, no outline
- Blocking `root.mainloop()` — close the window or kill the process to stop

## Development Conventions

### Style observed in existing code
- Variables: `snake_case` (e.g., `desktop_path`, `last_save_time`, `mousecurrentX`)
- File names: `PascalCase` with `.py` extension
- Constants / OpenCV flags: `UPPER_CASE` (e.g., `WINDOW_NORMAL`, `WND_PROP_TOPMOST`)
- Infinite loops use `while True:`
- No type hints, no docstrings, no inline comments beyond brief labels

### Known code issues to be aware of (do not silently fix without discussion)
- `Mousemover.py`: `Button` is imported but never used
- `Mousemover.py`: missing spaces around `=` on lines 19–20 (`=random.randint(...)`)
- `Screengrab.py`: comment says "~10 fps" but the framerate variable is set to 60
- No error handling in `Mousemover.py` or `Overlay.py`

## Running Scripts

Each script is run directly with Python — no build step required:

```bash
python Mousemover.py
python Screengrab.py
python Overlay.py
```

Scripts are independent and can be run simultaneously if needed.

## Testing

There are no tests. If adding tests in the future, `pytest` is the recommended framework.

## Git Workflow

- Main branch: `master`
- Feature/AI branches follow the pattern: `claude/<description>-<session-id>`
- Commit messages in the existing history are brief imperative phrases (e.g., `Delete hotkey.py`, `Create alwaytsontopmacro`)
- Push with: `git push -u origin <branch-name>`

## What AI Assistants Should Know

- **Do not create a `requirements.txt`, `setup.py`, or `pyproject.toml` unless explicitly asked** — the project is intentionally minimal
- **Do not add error handling, logging, or abstractions speculatively** — keep changes focused and minimal
- **Do not refactor working scripts** unless the task specifically requests it
- **Do not merge scripts** into a shared module without explicit instruction — the three scripts are intentionally independent
- Each script is a long-running process; changes to loop logic or sleep timings have direct behavioral consequences and should be made carefully
- The project targets desktop environments with a physical display; scripts will fail or behave unexpectedly in headless/CI environments
