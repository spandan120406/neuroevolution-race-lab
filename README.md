# 🏎️ Linework — Neuroevolution Race Lab

An interactive browser-based neuroevolution experiment where autonomous cars learn to navigate a racing circuit through neural networks, genetic selection, and mutation.

## Overview

**Linework Race Lab** demonstrates how artificial evolution can produce increasingly capable driving behaviour.

Instead of following a predefined racing line, each car uses distance sensors and a small neural network to make its own steering and throttle decisions.

Cars that perform better survive and pass their neural-network weights to the next generation. Through repeated selection and mutation, the population has the opportunity to improve its driving performance.

The entire simulation runs directly in your browser.

## Features

- **Live Racing Simulation:** Watch 120 autonomous cars navigate a procedurally defined racing circuit.
- **Neural Networks:** Each car uses a feed-forward neural network with 8 hidden neurons.
- **Distance Sensors:** Seven wall-distance sensors provide environmental input.
- **Genetic Algorithm:** The top 10% of cars are selected to reproduce.
- **Mutation:** New generations are created by introducing random changes to inherited neural-network weights.
- **Live Telemetry:** Monitor active cars, generation performance, best distance, and lap progress.
- **Performance History:** Visualize the best distance achieved across completed generations.
- **Simulation Controls:** Pause, resume, reset, and adjust simulation speed.
- **Responsive Interface:** Designed for desktop and smaller screens.
- **Zero Dependencies:** No external libraries, frameworks, APIs, or backend services are required.

## How It Works

### 1. Initialization

The simulation creates a population of 120 cars, each with randomly initialized neural-network weights.

### 2. Environmental Sensing

Each car uses seven distance rays to detect the boundaries of the racing track.

### 3. Neural Network

Sensor readings are processed through a small feed-forward neural network:

- 7 input neurons
- 8 hidden neurons
- 2 output neurons

The outputs determine the car's steering and throttle.

### 4. Evaluation

Cars are evaluated according to their forward progress around the circuit.

A car is eliminated when:
- It collides with the track boundary.
- It fails to make forward progress for 2.6 seconds.

Each generation has a maximum evaluation time of 42 seconds.

### 5. Selection and Mutation

After evaluation:
- The top 10% of cars are selected.
- Their neural-network weights are preserved.
- The remaining population is generated through mutated offspring.
- The next generation begins.

This process repeats continuously.

## Simulation Controls

| Control | Description |
|---|---|
| Pause / Resume | Stop or continue the simulation |
| 1× | Normal simulation speed |
| 2× | Double simulation speed |
| 4× | Four times simulation speed |
| Reset Population | Start a new evolutionary experiment |

## Technology Stack

- HTML5
- CSS3
- Vanilla JavaScript
- HTML Canvas API
- Neural Networks
- Genetic Algorithms
- Browser Animation API

## Project Structure

```text
neuroevolution-race-lab/
│
├── index.html       # Complete application and simulation
├── DESIGN.md        # Design system and visual guidelines
├── PRODUCT.md       # Product requirements and behaviour
└── README.md        # Project documentation
```

## Getting Started

No installation or package manager is required.

### Option 1: Open Directly

Download or clone the repository and open `index.html` in your browser.

### Option 2: Run a Local Server

Clone the repository:

```bash
git clone https://github.com/spandan120406/neuroevolution-race-lab.git
```

Navigate into the project:

```bash
cd neuroevolution-race-lab
```

Start a local development server:

```bash
python3 -m http.server 8000
```

Open:

```text
http://localhost:8000
```

## Deployment

This project can be deployed using any static hosting provider, including:

- GitHub Pages
- Vercel
- Netlify

No environment variables, API keys, or backend configuration are needed.

## Project Goals

The goal of this project is to make neuroevolution easier to understand through a visual, interactive experiment.

It demonstrates how simple neural networks, environmental feedback, selection, and mutation can work together to produce autonomous behaviour.

## License

No license has been specified yet. Please check the repository's licensing terms before redistributing or reusing this project.

---

**Built as an interactive exploration of neuroevolution and autonomous driving.**
