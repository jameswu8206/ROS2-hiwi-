# ROS2 HiWi + System-Level Programming

Code from my student-assistant (HiWi) work at FAU, Chair of Electrical Smart City Systems (LITES), and from the FAU *System-level Programming* course. This is the project documentation of projects that I have done so far.

## 1. `consensus_algo/` — distributed min-consensus (ROS2, Python)

Four ROS2 nodes, one per robot. Each robot only knows its own distance to a target and talks only to its neighbours. Every node keeps the smallest distance it has heard and re-broadcasts it, so after a few rounds all robots agree on which one is closest.

Topology (one topic per directed edge, e.g. `edge12` = robot 1 → robot 2):

```
  R1 ── R2 ── R3
         \    /
          \  /
           R4
```

- custom message `interfaces/msg/Consensus` (`dist`, `from_robot`)
- each node: `min(dist_list)` on every received message, then publish to all neighbours

## 2. `communication/` — star network with a user node (ROS2, Python)

Robot 3 is the hub; robots 1, 2, 4 only talk to it. A user publishes a target `Point` on `from_user`; each robot computes its Euclidean distance to the target, sends `Communicate(x, y, dist, robot)` through the hub, and results are forwarded back to the user on `to_user`.

```
R1 ─┐
R2 ─┼── R3 (hub) ── user (from_user / to_user)
R4 ─┘
```

Message: `communication/Communicate msg.msg` (`x`, `y`, `dist`, `robot`).

### Running the ROS2 parts

These files are the node scripts only. They expect a ROS2 workspace with an `interfaces` package that defines `Consensus.msg` and `Communicate.msg`, and are run one node per terminal (`python3 robot1.py`, ... each asks for its initial position on stdin). The package boilerplate (`package.xml`, `setup.py`) was not committed. Used with ROS2 Humble (later migrated to Jazzy during the HiWi).

## 3. `system level programming/` — C (FAU course)

| File | Target | What it does |
|---|---|---|
| `mish.c` | Linux | Mini shell: `fork` / `execvp` / `waitpid`, background jobs with `&` kept in a linked list, `SIGCHLD` handler |
| `printdir.c` | Linux | Directory listing with file sizes and totals (`opendir`, `stat`) |
| `concat.c` | Linux | Own `str_len` / `str_cpy` / `str_cat` without `<string.h>` |
| `traffic_light.c` | ATmega (SPiCboard) | Traffic light state machine with timer interrupts, sleep mode, 7-segment display |
| `snake.c`, `game.c`, `led.c`, `library.c` | ATmega (SPiCboard) | LED / ADC / button exercises (`game.c`, `library.c` use raw `avr/io.h` registers); need the course's `libspicboard` |

### Demo (Linux programs)

```bash
gcc -Wall -o mish "system level programming/mish.c"
printf 'echo hello from mish\nls\nsleep 1 &\n' | ./mish
```

Output (Linux VM):

```
mish> hello from mish
Exit status [1471] = 0
mish> README.md
communication
consensus_algo
desktop.ini
system level programming
Exit status [1472] = 0
mish> Started [1473]
```

```
$ ./printdir communication
communication:
44	Communicate msg.msg
1715	_com1.py
...
5 Files; 8637 Bytes
```

## Context

- HiWi (2024–2025): ROS2 simulation/navigation with TurtleBot4 + Gazebo, Humble → Jazzy migration, literature research on consensus algorithms and 6G sub-networks. Only the node scripts above are in this repo.
- Later HiWi work (domain adaptation, FPGA/MPC) is not in this repo.
