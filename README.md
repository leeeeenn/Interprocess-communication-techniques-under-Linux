# Rescue Robot Path Optimization System
**ENCS4330 – Real-Time Applications & Embedded Systems**
Birzeit University | Instructor: Dr. Hanna Bullata | Semester 1, 2025/2026

---

## Overview

This project implements a **genetic algorithm (GA)**-based path planning system for autonomous rescue robots navigating a 3D collapsed building environment. Multiple robots are coordinated to locate and deliver supplies to survivors while maximizing coverage, minimizing travel time, and avoiding hazardous debris.

The system is built in **C on Linux**, leveraging **POSIX IPC** (shared memory, message queues, semaphores) for parallel fitness evaluation across a pool of worker processes.

---

## Features

- 3D grid-based building simulation with obstacles (debris) and survivor locations
- Genetic algorithm with tournament selection, crossover, mutation, and elitism
- 26-directional movement for realistic 3D path traversal
- Multi-robot coordination with fog-of-war discovery and multi-trip rescue logic
- Parallel fitness evaluation via a persistent worker process pool
- Four algorithm variants for benchmarking:
  - A\* baseline
  - Sequential GA
  - Parallel GA (poorly tuned)
  - Parallel GA (well tuned)
- OpenGL/GLFW real-time 3D visualization
- External config files (`map.txt`, `params.txt`) — no recompilation needed

---

## Project Structure

```
.
├── main.c                  # Entry point, menu, algorithm selection
├── ga.c / ga.h             # Genetic algorithm core (selection, crossover, mutation, elitism)
├── fitness.c / fitness.h   # Fitness function evaluation
├── grid.c / grid.h         # 3D grid representation and pathfinding utilities
├── ipc.c / ipc.h           # Shared memory, message queues, semaphore setup/teardown
├── worker.c / worker.h     # Worker process pool management
├── astar.c / astar.h       # A* baseline implementation
├── visualize.c / visualize.h  # OpenGL/GLFW real-time 3D visualization
├── map.txt                 # Grid layout definition (obstacles, survivors, dimensions)
├── params.txt              # GA and runtime parameters
└── Makefile
```

---

## Build

```bash
make
```

For debug build (with gdb symbols):

```bash
make debug
# then: gdb ./rescue_robot
```

---

## Usage

```bash
./rescue_robot params.txt
```

If `params.txt` is omitted, built-in default values are used.

### Interactive Menu

```
1. Run A* baseline
2. Run Sequential GA
3. Run Parallel GA (default tuning)
4. Run Parallel GA (optimized tuning)
5. Run full benchmark comparison
6. Evolve one generation (step mode)
7. Launch visualization
0. Exit
```

---

## Configuration Files

### `map.txt`

Defines the 3D grid: dimensions, obstacle positions, survivor locations, and robot start positions.

```
# Format: ROWS COLS FLOORS
10 10 5

# Obstacles: x y z
OBSTACLE 2 3 1
...

# Survivors: x y z priority
SURVIVOR 5 7 2 HIGH
...
```

### `params.txt`

Controls all GA and runtime parameters:

```
POPULATION_SIZE     50
MAX_GENERATIONS     200
MUTATION_RATE       0.05
CROSSOVER_RATE      0.8
ELITISM_PERCENT     10
TOURNAMENT_SIZE     5
NUM_ROBOTS          6
NUM_WORKERS         4
STAGNATION_LIMIT    20

# Fitness weights
W1_SURVIVORS        1000
W2_COVERAGE         1
W3_PATH_LENGTH      2
W4_RISK             5
```

---

## Fitness Function

```
f = w1 * survivors_rescued
  + w2 * coverage_area
  - w3 * path_length
  - w4 * risk_exposure
```

**Weight tuning note:** `W1_SURVIVORS` must be substantially larger than `W2_COVERAGE` (recommended ratio ≥ 100:1) to prevent the GA from optimizing for area exploration over actual rescue.

---

## IPC Architecture

| Mechanism | Purpose |
|-----------|---------|
| POSIX Shared Memory | Grid state, chromosome data, Config struct |
| POSIX Message Queues | Job dispatch to workers and result collection |
| POSIX Semaphores | Worker synchronization |

Workers are initialized **lazily** on the first call to `evaluate_population_parallel()`. Sequential GA runs produce **no worker processes**. IPC setup/teardown time is excluded from benchmark measurements.

---

## Visualization

Requires OpenGL and GLFW. Install dependencies:

```bash
sudo apt install libglfw3-dev libgl1-mesa-dev libglu1-mesa-dev
```

The visualizer is built alongside the main binary via `make` and launched from the menu (option 7) or directly:

```bash
./rescue_robot_vis
```

Renders a real-time 3D view of the grid, robot paths, obstacles, and survivor locations using OpenGL.

---

## Debugging

```bash
make debug
gdb ./rescue_robot
(gdb) run params.txt
```

Check worker process count at runtime:

```bash
ps aux | grep rescue_robot | grep -v grep | wc -l
```

---

## Algorithm Variants Compared

| Variant | Description |
|---------|-------------|
| A\* Baseline | Deterministic shortest-path per survivor, no optimization |
| Sequential GA | Single-process GA, full population evaluated serially |
| Parallel GA (default) | Worker pool, default params (may be suboptimal) |
| Parallel GA (tuned) | Worker pool, optimized weights and parameters |

Benchmark output shows survivors rescued, coverage %, path length, and wall-clock time for each variant.

---

## Dependencies

- GCC with C99 support
- POSIX-compliant Linux (tested on Ubuntu 22.04 / WSL2)
- OpenGL, GLFW3, GLU (`libglfw3-dev`, `libgl1-mesa-dev`, `libglu1-mesa-dev`)

---

## Authors

Birzeit University — ECE Department
ENCS4330, Semester 1, 2025/2026
