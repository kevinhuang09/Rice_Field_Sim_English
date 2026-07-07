# 🌾 Rice Field Sim

A **grid-based path planning simulator** built with **Python + Tkinter**. A 3×3 vehicle starts from the bottom-left corner of a rice field and moves through the grid following a pluggable "movement strategy," ultimately reaching a designated exit. The simulation is visualized in real-time, and each step's trajectory, result summary, and **path image (PNG)** are automatically exported to files.

> **Project Purpose**: An educational/experimental demonstration of the **Strategy Pattern** and a **path algorithm sandbox**. You can easily add your own movement strategies and observe how the vehicle navigates the field, how much distance it travels, and whether it successfully reaches the exit.

---

## 📑 Table of Contents

- [Project Features](#-project-features)
- [Screen Preview](#-screen-preview)
- [Project Structure](#-project-structure)
- [Environment Requirements & Installation](#-environment-requirements--installation)
- [Quick Start](#-quick-start)
- [Core Concepts](#-core-concepts)
- [Built-in Movement Strategies](#-built-in-movement-strategies)
- [How to Create a Custom Movement Strategy](#-how-to-create-a-custom-movement-strategy)
- [Output Results Explanation](#-output-results-explanation)
- [Configuration Parameters](#-configuration-parameters)
- [License](#-license)

---

## ✨ Project Features

- **Real-time Visualization**: Uses Tkinter Canvas to draw the grid, exits, and vehicle, presenting movement as step-by-step animation.
- **Movement Trajectory Arrows**: Each step is marked with an arrow indicating direction, fully displaying the vehicle's path.
- **Path Image Export**: The simulation is simultaneously drawn to a Pillow canvas and exported as a PNG path image upon completion, with content matching the display (grid, exits, arrows, vehicle).
- **Strategy Pattern Architecture**: Movement strategies are completely decoupled from the simulation engine; adding new strategies requires no changes to core code.
- **Configurable Field**: Grid width/height, cell pixels, vehicle size, and exit positions are all freely configurable.
- **Multi-exit Support**: Multiple exits can be configured; the vehicle automatically selects the exit closest by Manhattan distance.
- **Distance Calculation**: Straight-line movement adds `car_size` units; diagonal movement is weighted by √2 (more realistic).
- **Auto-save**: Upon simulation completion, automatically exports step-by-step trajectory log, result summary, and path image.

---

## 🖼 Screen Preview

After execution, a window appears with:
- Light gray grid lines = rice field grid
- Green square (labeled "Exit") = target exit
- Blue square = vehicle (3×3 size)
- Orange arrows = vehicle's movement trajectory
- Text at top of window = current strategy name, cumulative movement distance

```
Strategy: spiral + dash | Total Distance: xxx cells (3 cells per move)
┌─────────────────────────────┐
│ · · · · · · · · · · · · · │
│ · · · · · · · · · · · · · │
│ · · · · · · · · ┌──┐ · · · │ ← Exit
│ · · · · · · · · └──┘ · · · │
│ ┌──┐ · · · · · · · · · · · │ ← Vehicle
│ └──┘ · · · · · · · · · · · │
└─────────────────────────────┘
```

---

## 📂 Project Structure

```plaintext
Rice_field_sim/
├── build.sh # One-click shell script to create project skeleton
├── revise.md # Development revision log
└── RiceFieldSim/
    ├── main.py # Program entry point (configure field, select strategy, start simulation)
    ├── README.md # Environment setup instructions
    ├── requirements.txt # Dependency list
    ├── core/ # Core modules (infrastructure independent of strategies)
    │   ├── __init__.py
    │   ├── grid.py # Grid: field grid, coordinate conversion, exit calculation
    │   ├── car.py # Car: vehicle state, movement, distance accumulation
    │   └── simulator.py # Simulator: Tkinter visualization, path drawing, simulation main loop
    ├── strategies/ # Movement strategies (pluggable)
    │   ├── __init__.py
    │   ├── base.py # MovementStrategy: abstract base class for strategies
    │   └── spiral_dash.py # SpiralDashStrategy: spiral + dash movement strategy
    └── results/ # Simulation results output folder
        ├── .gitkeep
        └── picture/ # Path images (PNG) output folder
```

---

## 🛠 Environment Requirements & Installation

- **Python Version**: 3.10.0
- **Virtual Environment Name**: `RiceFieldSim`
- **Dependencies**:
  - `tkinter`: Real-time visualization (built-in Python standard library; included in most distributions)
  - `pillow`: Export simulation path as PNG image

### Creating Environment with Conda / Mamba

```bash
# Use mamba (faster) or replace mamba with conda
mamba create -n RiceFieldSim python=3.10.0
conda activate RiceFieldSim
# Install dependencies
pip install -r requirements.txt
```

**requirements.txt** contents:
```
pillow
```

If your environment (e.g., certain minimal Linux distributions) lacks tkinter, install it separately per your system. For example, Ubuntu / WSL:
```bash
sudo apt-get install python3-tk
```

If Chinese characters on PNG (e.g., "Exit") display as boxes, install Chinese fonts:
```bash
sudo apt-get install fonts-noto-cjk
```

---

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/kevinhuang09/Rice_field_sim.git
cd Rice_field_sim
```

### 2. (Optional) Rebuild Skeleton with Script

`build.sh` can create the entire folder structure and blank file skeleton in one command:

```bash
bash build.sh # Creates project named RiceFieldSim by default
bash build.sh MyProject # Or customize the project name
```

### 3. Run the Simulation

```bash
cd RiceFieldSim
python main.py
```

### 4. Switch Movement Strategy

Open `main.py` and switch the strategy to execute at the bottom:

```python
if __name__ == "__main__":
    main("spiral_dash")
```

---

## 🧠 Core Concepts

### `core/grid.py` — Field Grid `Grid`

Describes the field itself and all coordinate-related calculations:

| Property / Method | Description |
|---|---|
| `grid_width` / `grid_height` | Grid width and height (in cells) |
| `cell_pixel` | Pixel size of each cell on screen |
| `car_size` | Vehicle side length (in cells); also the step size per move |
| `offset` | Screen margin |
| `exits` | List of exits (supports multiple) |
| `canvas_width` / `canvas_height` | Canvas dimensions auto-calculated from grid |
| `max_x` / `max_y` | Maximum coordinates reachable by vehicle's bottom-left corner (`grid_width - car_size`) |
| `nearest_exit(x, y)` | Returns the exit **closest by Manhattan distance** to current position |
| `to_canvas_coords(gx, gy)` | Converts grid coordinates to Tkinter canvas pixel coordinates (with Y-axis flip so origin is bottom-left) |

### `core/car.py` — Vehicle `Car`

Tracks vehicle position and cumulative movement distance:

- `move_to(new_x, new_y)`: Move vehicle and accumulate distance.
- **Straight-line movement**: Distance increases by `car_size` cells.
- **Diagonal movement** (X and Y change simultaneously): Distance calculated as `car_size × √2 ≈ car_size × 1.414`.
- `position`: Returns current `(x, y)` coordinates.

### `core/simulator.py` — Simulation Engine `Simulator`

The main controller of the entire simulation, responsible for:

1. Creating Tkinter window and canvas, simultaneously creating Pillow canvas, drawing grid, exits, and vehicle.
2. Periodically calling `_tick()` based on `delay_ms`, allowing the strategy to take one step per tick.
3. Marking each step with an arrow indicating direction, synchronized to both screen and Pillow canvas.
4. Progressively printing and collecting trajectory log for each step in terminal.
5. Determining if simulation ends (strategy returning `False` indicates end).
6. Upon completion, calling `strategy.on_finish()` and writing trajectory log, result summary, and path image to `results/`.

---

## 🧭 Built-in Movement Strategies

All strategies inherit from `MovementStrategy` abstract class in `strategies/base.py` and must implement the `step(self, grid, car)` method.

### `SpiralDashStrategy` (`spiral_dash.py`) — "Spiral + Dash"

**Name**: `spiral + dash`

Divided into two phases:

#### 1. **Spiral Phase**

- Vehicle moves in sequence: `RIGHT → UP → LEFT → DOWN`, spiraling inward.
- Prioritizes moving in "large steps" (`car_size` cells); if remaining space is insufficient for a large step but space exists, fills with "small steps" along the edge.
- When hitting boundary, **safely turns** and **shrinks the movable boundary** (spiral converges inward).
- Immediately attempts one step in the new direction after turning, avoiding idle spinning.
- When spiral converges and can no longer move, switches to dash phase.

#### 2. **Dash Phase**

- Directly approaches the **nearest exit**, moving toward it with `car_size` as step size each turn.
- Ends simulation upon reaching exit coordinates.

---

## 🧩 How to Create a Custom Movement Strategy

Just three steps to add your own strategy:

**Step 1**: Create a new file in `strategies/`, e.g., `my_strategy.py`:

```python
from strategies.base import MovementStrategy

class MyStrategy(MovementStrategy):
    name = "my awesome strategy"
    
    def __init__(self, grid):
        # Initialize any state you need here
        pass
    
    def step(self, grid, car):
        """
        Called once per tick to move the vehicle one step.
        Return True -> simulation continues
        Return False -> simulation ends
        """
        target_x, target_y = grid.nearest_exit(car.x, car.y)
        # ... your movement logic ...
        car.move_to(new_x, new_y)
        if (car.x, car.y) == (target_x, target_y):
            return False
        return True
```

**Step 2**: Import and register in `main.py` to `STRATEGY_REGISTRY`:

```python
from strategies.my_strategy import MyStrategy

STRATEGY_REGISTRY = {
    "spiral_dash": lambda grid: SpiralDashStrategy(grid),
    "my_strategy": lambda grid: MyStrategy(grid),  # ← Add this line
}
```

**Step 3**: Call at the bottom of `main.py`:

```python
if __name__ == "__main__":
    main("my_strategy")
```

---

## 📄 Output Results Explanation

After each simulation completes, `Simulator` generates **three outputs** in the `results/` folder (filenames include timestamp and strategy name):

### 1. **Step-by-step Trajectory Log**: `results/YYYYMMDD_HHMMSS_<strategy>_log.txt`

```
Strategy: spiral + dash
Time: 20260706_183814
========================================
step 1 | Position ( 3, 0) | Cumulative Distance 3 cells
step 2 | Position ( 6, 0) | Cumulative Distance 6 cells
...
```

### 2. **Result Summary**: `results/YYYYMMDD_HHMMSS_<strategy>_summary.txt`

```
==== Simulation Result Summary ====
Strategy Name : spiral + dash
Total Steps : 42
Total Movement Distance : 168 cells
Final Position : (27, 27)
Reached Exit: Yes
```

### 3. **Path Image**: `results/picture/YYYYMMDD_HHMMSS_<strategy>.png`

Complete movement path image with content matching Tkinter display (grid, exits, movement arrows, vehicle).

---

## ⚙️ Configuration Parameters

Adjust simulation settings in `main.py` via `Grid(...)` and `Simulator(...)`:

```python
grid = Grid(
    grid_width=30,      # Grid width (in cells)
    grid_height=32,     # Grid height (in cells)
    cell_pixel=20,      # Pixels per cell
    car_size=3,         # Vehicle side length / step size
    offset=10,          # Screen margin
    exits=[(27, 27)]    # Exit coordinates (can be multiple)
)

sim = Simulator(
    root,
    strategy=strategy,
    grid=grid,
    delay_ms=100,       # Animation delay between steps (milliseconds); smaller = faster
    results_dir="results"  # Results output folder
)
```

---

## 📜 License

This project does not specify a license. All rights are reserved until the copyright holder provides further authorization.

---

> Developed by kevinhuang09 · Rice Field Sim 🌾
