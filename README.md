# 🧩 Maze Hunt and Kill

A Python maze generator built using **Pygame** and the **Hunt and Kill algorithm**.

Watch randomly generated perfect mazes come to life in real time. The algorithm is visualized step by step, with highlighted visited cells and a moving indicator showing its current position. Control the generation speed, pause the process, step through it one move at a time, and generate new mazes whenever you want.

## ✨ Features

- **Hunt and Kill Algorithm** – Generates random perfect mazes without loops.
- **Random Starting Position** – Each maze generation begins from a randomly selected cell.
- **Randomized Hunt Scan** – The hunt phase starts scanning from a random row, so new corridors don't always begin at the top of the maze.
- **Real-time Visualization** – Watch the maze being generated step by step.
- **Visited Cell Highlighting** – Cells are filled with a subtle color as they are visited.
- **Walker Highlighting** – A highlighted indicator shows the current position of the algorithm.
- **Phase Indicators** – Displays whether the algorithm is currently in the Kill or Hunt phase.
- **Adjustable Speed** – Control how quickly the maze generates.
- **Pause and Resume** – Pause or continue generation at any time.
- **Manual Stepping** – While paused, advance the generation one step at a time.
- **Restart** – Generate a completely new maze.
- **Maze Validation** – Uses Breadth-First Search (BFS) to verify maze connectivity and ensure there are no loops.

## 🛠️ Built With

- Python
- Pygame

## 📥 Getting Started

### Prerequisites

- Python 3.x
- Pygame

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/Kaushik-Daksh/Maze_Hunt_and_Kill.git
```

**2. Navigate to the project directory**

```bash
cd Maze_Hunt_and_Kill
```

**3. Install Pygame**

```bash
pip install pygame
```

**4. Run the project**

```bash
python maze_algorithm.py
```

## 🎮 Controls

| Key | Action |
|:---:|---|
| `↑` | Increase generation speed |
| `↓` | Decrease generation speed |
| `SPACE` | Pause / Resume |
| `→` | Advance one step (while paused) |
| `R` | Restart maze generation |
| `ESC` | Quit |

### Generation Speed

The generation speed follows this sequence:

`1 → 15 → 30 → 60 → 90 → 120 → ...`

The initial generation speed is **30 steps per second**.

Generation speed is measured in steps per second and is independent of the rendering FPS.

### Manual Stepping

Press `SPACE` to pause, then press `→` to advance the algorithm by a single step. Each step is one move of the walker during the Kill phase, or one complete hunt (finding the next cell and connecting it) during the Hunt phase.

## 🧠 Algorithm: Hunt and Kill

The Hunt and Kill algorithm is a randomized maze-generation algorithm that works in two phases.

### 1. Kill Phase

- Start at a randomly selected cell.
- Mark the current cell as visited.
- Randomly choose an unvisited neighboring cell.
- Remove the wall between the current cell and the chosen neighbor.
- Move to that neighbor.
- Repeat until there are no unvisited neighboring cells.

### 2. Hunt Phase

- Scan the grid row by row, starting from a randomly chosen row and wrapping around, for an unvisited cell with at least one visited neighbor.
- Randomly select one of its visited neighbors.
- Remove the wall between the two cells.
- Return to the Kill Phase from the newly discovered cell.

These phases repeat until every cell has been visited. An entrance is then opened in the top wall of the top-left cell, and an exit in the bottom wall of the bottom-right cell.

The process is visualized in real time, allowing you to observe the algorithm's movement and transitions between the two phases.

## 🧪 Maze Validation

The generated maze is checked using **Breadth-First Search (BFS)**.

A perfect maze must satisfy two conditions:

1. Every cell must be reachable from every other cell.
2. The maze must contain exactly `N - 1` internal passages, where `N` is the total number of cells.

This ensures that the maze is connected and contains no loops, meaning there is exactly one path between any two cells.

The program displays a validation result after generation is complete.

## ⚙️ Configuration

You can modify the following constants in `maze_algorithm.py`:

| Variable | Default | Description |
|---|---:|---|
| `CELL_SIZE` | `30` | Size of each cell in pixels |
| `COLS` | `25` | Number of columns |
| `ROWS` | `18` | Number of rows |
| `FPS` | `60` | Rendering frame rate |
| `GENERATION_SPEED` | `30` | Initial generation speed |
| `WALL_THICKNESS` | `2` | Thickness of maze walls |

You can also customize the colors used for the background, walls, HUD, visited cells, and current walker.

## 📁 Project Structure

```text
Maze_Hunt_and_Kill/
│
├── maze_algorithm.py
└── README.md
```

## 🚀 Future Scope

There are plenty of possibilities for expanding this project:

- [ ] **Maze Solving** – Implement algorithms like BFS, DFS, and A* to automatically solve generated mazes.
- [ ] **Playable Mazes** – Allow users to navigate through generated mazes using keyboard controls.
- [ ] **Color Themes** – Introduce customizable colors, backgrounds, and visual themes.
- [ ] **Adjustable Dimensions** – Allow users to change the maze size.
- [ ] **Difficulty Settings** – Generate mazes with different sizes and configurations.
- [ ] **Generation Statistics** – Display generation time, visited cells, and other useful statistics.
- [ ] **Save and Export** – Export generated mazes as images.
- [X] **Step-by-Step Visualization** – Allow users to observe and control individual steps of the Kill and Hunt phases.
- [X] **Manual Step Control (Forward)** – Advance the maze generation one step at a time while paused.
- [ ] **Step Backwards** – Reverse the maze generation one step at a time.
- [ ] **Multiple Algorithms** – Add other maze-generation algorithms such as Recursive Backtracking, Prim's, and Kruskal's.

---

Feel free to explore, modify, and learn from the project!