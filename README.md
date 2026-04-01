# Vehicle Routing with Simulated Annealing

A Python project that solves a real-world-style Vehicle Routing Problem (VRP) — assigning packages to trucks and optimizing delivery routes using Simulated Annealing.

Built independently as a personal project.

---

## Overview

Given a set of packages (each with a destination, weight, and priority) and a fleet of trucks (each with a weight capacity), this project:

1. Loads vehicles and packages from text files
2. Assigns packages to trucks respecting weight capacity
3. Optimizes each truck's delivery route using **Simulated Annealing**
4. Visualizes the final routes on a 2D map using matplotlib

---

## Project Structure

```
├── main.py          # Entry point — runs the full pipeline
├── vehicle.py       # Vehicle class with capacity and route tracking
├── package.py       # Package class with destination, weight, priority
├── SA.py            # Simulated Annealing optimizer
├── plot.py          # Route visualization with matplotlib
├── Vehicle.txt      # Input: truck capacities
├── Package.txt      # Input: package data
└── README.md
```

---

## Input Files

**`Vehicle.txt`** — one capacity value per truck (kg):
```
50
25
33
41
62
```

**`Package.txt`** — each line: `(x,y) weight priority`
```
(5,5) 12.5 2
(10,10) 13.0 1
...
```

Priority levels: 1 = high, 2 = medium, 3 = low

---

## How It Works

### Package & Vehicle Loading
- `Package` and `Vehicle` classes parse their respective `.txt` files
- Each vehicle tracks its current load, assigned packages, and route

### Simulated Annealing (`SA.py`)
- Optimizes the delivery order for each truck
- Starts with an initial route and iteratively explores neighboring solutions
- Accepts worse solutions with a decreasing probability (temperature cooling), avoiding local optima

### Visualization (`plot.py`)
- Plots the shop at origin (0, 0)
- Draws each truck's route in a distinct color
- Labels all delivery destinations with coordinates

---

## Requirements

```bash
pip install matplotlib
```

Run the project:
```bash
python main.py
```

---

## Example Output

Each truck's optimized route is displayed on a 2D grid, starting and ending at the shop, with labeled stops along the way.

---

## Author

Built independently as a personal AI/optimization project.
