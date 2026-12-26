# Schedule_OS: Dual Intersection Traffic Simulator

A traffic-control simulation in C that puts core operating-system concepts to work: processes, threads, pipes, semaphores, mutexes, signals and priority scheduling.

Fifteen vehicles arrive at two connected intersections, **F10** and **F11**. Each intersection is run by its own controller process, which decides who may cross. Ambulances and fire trucks get priority, long-waiting vehicles are promoted, and an SDL2 window shows it all live.

![Simulator window during an emergency, with an ambulance approaching F10 while other vehicles clear the intersections](docs/screenshot.png)

## Features

- **Priority scheduling:** emergency vehicles first, then buses, then everything else.
- **Emergency handling:** an emergency at one intersection holds normal traffic at both. Vehicles already crossing are allowed to finish.
- **Starvation prevention:** a low-priority vehicle becomes MEDIUM after 5 retries, and any vehicle becomes HIGH after 10.
- **Conflict checking:** a vehicle is checked against every direction already inside the intersection.
- **Direction quota:** limits how many vehicles from one direction can join a crossing in progress.
- **Exponential backoff:** denied vehicles wait 80 ms, doubling up to 800 ms. High-priority vehicles retry every 50 ms.
- **Bounded parking:** each intersection has 10 spots and a waiting queue of 5. Vehicles skip parking when the intersection is congested.
- **Live window:** animated vehicles, traffic signals, parking lots, counters and an event feed.
- **Final report:** wait times, denials, priority boosts and emergency response time.
- **Clean shutdown:** `Ctrl+C` stops the threads, reaps the child processes and releases resources.

## Getting started

You need Linux (or WSL with GUI support), GCC, SDL2, SDL2_ttf and the DejaVu Sans font.

**1. Install the dependencies** (Ubuntu/Debian)

```bash
sudo apt update
sudo apt install build-essential libsdl2-dev libsdl2-ttf-dev fonts-dejavu-core
```

**2. Clone and build**

```bash
git clone https://github.com/RoshailAhmad/Schedule_OS.git
cd Schedule_OS
gcc -x c OS_traffic_signal_project.c.txt -o traffic_sim -pthread -lSDL2 -lSDL2_ttf -lm
```

The source file ends in `.txt`, so `-x c` is needed to tell GCC to treat it as C.

**3. Run**

```bash
./traffic_sim
```

A run takes about 30 seconds. The results then appear in the window and the full report is printed in the terminal. Press `Esc` or close the window to exit. Vehicle order, origins and directions are random, so every run is different.

### Options

| Option | Effect |
|---|---|
| `--speed X` | Simulation speed from 0.05 to 2. `1` is full speed; the default is `0.2`, five times slower, so you can follow it. |
| `--no-gui` | Terminal output only, for example over SSH. Runs at full speed unless you also set `--speed`. |

With debug logging, add `-DDEBUG_ENABLE` to the build command.

## Reading the window

| Vehicle | Colour | Count | Priority |
|---|---|---|---|
| Ambulance | White with red cross | 1 | HIGH |
| Fire truck | Red | 1 | HIGH |
| Bus | Blue | 2 | MEDIUM |
| Car | Green | 5 | LOW |
| Bike | Yellow | 2 | LOW |
| Tractor | Orange | 4 | LOW |

- **Number tags** show the vehicle ID. The tag colour is its current priority (red high, amber medium, grey low), so you can see a vehicle being boosted.
- **Signals** turn green while the controller has a vehicle crossing from that approach.
- **A red glow** at both intersections means an emergency is active.
- **Lanes:** straight traffic uses the main road, left turns use the inner lane of a side road, and right turns use the outer lane.

## How it works

```mermaid
flowchart LR
    subgraph P[Parent process]
        V[15 vehicle threads]
        G[GUI thread]
        L[Parking lots<br/>semaphores]
        V <--> L
    end
    subgraph C1[Child process]
        F10[F10 controller]
    end
    subgraph C2[Child process]
        F11[F11 controller]
    end
    V <-->|request and grant pipes| F10
    V <-->|request and grant pipes| F11
    F10 <-->|emergency pipes| F11
```

Each vehicle thread follows these steps:

1. Arrive at F10 or F11 after a random delay.
2. If it is an emergency vehicle, alert the controller. Otherwise, it may park first.
3. Ask to cross. If denied, back off and retry, up to 15 times. Emergency vehicles keep trying, and time spent held by an emergency does not count as a retry.
4. Cross. A vehicle going straight then drives to the other intersection and crosses there too.
5. If it is an emergency vehicle, clear the emergency.

### Which directions can cross together

| | Straight | Left | Right |
|---|---|---|---|
| **Straight** | No | No | Yes |
| **Left** | No | No | No |
| **Right** | Yes | No | Yes |

### OS concepts used

| Concept | Where it is used |
|---|---|
| Processes (`fork`, `waitpid`) | One controller process per intersection |
| Threads (`pthread`) | One per vehicle, plus the GUI |
| Pipes and `select` | Crossing requests, replies and emergency messages |
| Semaphores | Parking spots and the parking queue |
| Mutexes | Request/reply exchanges, parking counts, GUI state and console output |
| Atomics | Emergency flags and grant/denial counters |
| Signals | `SIGINT` for shutdown, `SIGTERM` for controllers |

## Sample report

Values from one run. Times are in simulation milliseconds, so they do not depend on `--speed`, except the emergency signal, which is the real time the controllers take to respond.

| Metric | Value |
|---|---|
| Vehicles simulated | 15 |
| Total crossing denials | 31 |
| Vehicles priority-boosted | 2 |
| Crossings abandoned | 0 |
| Average wait | 710 ms |
| Longest wait | 4071 ms |
| Average emergency signal | < 1 ms |

## Configuration

Change these constants near the top of the source file, then rebuild.

| Constant | Default | Meaning |
|---|---|---|
| `PARKING_SPOTS` | 10 | Spots per parking lot |
| `PARKING_QUEUE_MAX` | 5 | Vehicles that can wait for a spot |
| `MAX_CROSS_RETRIES` | 15 | Denials before a vehicle gives up |
| `STARVATION_MED_THRESH` | 5 | Retries before LOW becomes MEDIUM |
| `STARVATION_HIGH_THRESH` | 10 | Retries before promotion to HIGH |
| `DIR_QUOTA_MAX` | 4 | Direction quota |
| `BACKOFF_INIT_MS` / `BACKOFF_MAX_MS` | 80 / 800 | Retry delay range |
| `CONGESTION_DENY_THRESH` | 3 | Denials minus grants above which parking is skipped |

`NUM_VEHICLES` is tied to the fixed 15-entry `pool` array in `init_vehicles()`. Update both together.

## Known limitations

- **Vehicles can give up:** after 15 denials a vehicle skips the intersection, so priority boosting reduces starvation but does not guarantee a crossing.
- **Font:** the window needs DejaVu Sans or Liberation Sans. Without either, no text is drawn.
- **Window drawing is illustrative:** the controllers decide who crosses; positions and lanes are drawn from those decisions.

## Project structure

```
Schedule_OS/
├── OS_traffic_signal_project.c.txt   # Complete source code
├── docs/screenshot.png               # Image used in this README
└── README.md
```

## About

Operating Systems course project, Spring 2026.
