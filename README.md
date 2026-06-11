# Game of Life

Implementation of Conway’s Game of Life with text and graphical modes.

The project simulates the evolution of cells on a grid according to simple rules based on the state of neighboring cells.

## Overview

Conway’s Game of Life is a cellular automaton created by John Conway in 1970.

Each cell evolves from one generation to the next depending on its eight neighbors. The simulation can be run in text mode or graphical mode, with optional features such as cyclic borders, cell aging, and oscillation detection.

## Rules

| Situation                                      | Result                 |
| ---------------------------------------------- | ---------------------- |
| Dead cell with exactly 3 living neighbors      | Becomes alive          |
| Living cell with 2 or 3 living neighbors       | Survives               |
| Living cell with fewer than 2 living neighbors | Dies by isolation      |
| Living cell with more than 3 living neighbors  | Dies by overpopulation |

## Features

* Text mode
* Graphical mode
* Grid evolution by generation
* Cyclic border mode
* Cell aging mode
* Oscillation detection
* Grid loading from file
* Keyboard and mouse interactions

## Build and Run

### Text Mode

Compile:

```bash
make MODE=TEXTE
```

Run:

```bash
./bin/main grilles/grille(votre_grille).txt
```

### Graphical Mode

Compile:

```bash
make
```

Run:

```bash
./bin/main grilles/grille(votre_grille).txt
```

## Controls

### Text Mode

| Key     | Action                                  |
| ------- | --------------------------------------- |
| `Enter` | Advance one generation                  |
| `c`     | Enable or disable cyclic mode           |
| `v`     | Enable or disable cell aging            |
| `o`     | Enable or disable oscillation detection |
| `n`     | Load a new grid                         |
| `q`     | Quit                                    |

### Graphical Mode

| Input       | Action                                  |
| ----------- | --------------------------------------- |
| Left click  | Advance one generation                  |
| Right click | Quit                                    |
| `c`         | Enable or disable cyclic mode           |
| `o`         | Enable or disable oscillation detection |
| `n`         | Load a new grid                         |

## Switching Modes

Before switching between text and graphical mode, clean the project:

```bash
make clean
```

Then recompile with the required mode:

```bash
make
```

or:

```bash
make MODE=TEXTE
```

## Project Structure

```text
.
├── bin/
├── grilles/
├── src/
├── include/
├── Makefile
└── README.md
```

## Reference

Conway’s Game of Life is a classic cellular automaton used to study emergent behavior from simple local rules.

## Author

Setayesh Ghamat
