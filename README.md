# Python Black Hole

Python/OpenGL black hole visualizer built with `glfw`, `PyOpenGL`, and `numpy`.

## Files

- `black_hole.py`: main application
- `geodesic.comp`: compute shader for ray marching and lensing
- `grid.vert`: vertex shader for the spacetime grid
- `grid.frag`: fragment shader for the spacetime grid
- `requirements.txt`: Python dependencies

## Setup

```bash
python -m venv .venv
.venv/bin/pip install -r requirements.txt
```

## Run

```bash
.venv/bin/python black_hole.py
```

On Wayland systems that need an X11/GLX OpenGL path:

```bash
GLFW_PLATFORM=x11 .venv/bin/python black_hole.py
```
