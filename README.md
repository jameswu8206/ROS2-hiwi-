# ROS 2 Multi-Robot Consensus & Communication (FAU HiWi)

Work from my student-assistant (HiWi) position at **FAU Erlangen-Nürnberg**, Electrical Smart City Systems, 2024–2025. Goal: prototype **distributed coordination between robots** in ROS 2 as a software basis for multi-agent / 6G-subnetwork research.

## What I built

### 1. Distributed min-consensus (`consensus_algo/`)
Four ROS 2 nodes (`rclpy`) on a fixed communication graph. Each robot knows only its own distance to a target and talks only to its neighbours over directed topics (`edgeIJ`).

```
   R1 ── R2 ── R3
          \    /
           R4
```

- Each node keeps the minimum distance seen so far and re-broadcasts it once it has heard from **all** neighbours in the current round (synchronous rounds without a central clock).
- After at most *diameter* rounds every robot agrees on the global minimum, i.e. which robot is closest to the target, with **no central coordinator**.
- Custom message `interfaces/Consensus` (`dist`, `from_robot`).

### 2. Position sharing / relay network (`communication/`)
Four nodes exchange `(x, y, dist, robot_id)` with a custom `Communicate.msg`. A user command on `from_user` (`geometry_msgs/Point`) is propagated through the graph, and replies are forwarded on `to_user`.

### 3. Also done in the HiWi (not all code in this repo)
- ROS 2 **Humble → Jazzy** migration; turtlesim launch files, spawning, topic remapping, action clients.
- Star-topology consensus hub (average consensus broadcast on `/consensus_value`).
- Leader/follower distance-keeping model; TurtleBot 4 bring-up attempted. Hardware tests were blocked by network/GPU infrastructure, so the work moved to simulation.

## Run

Inside a ROS 2 workspace with an `interfaces` package that defines `Consensus.msg` / `Communicate.msg`:

```bash
ros2 run <pkg> robot1   # one terminal per robot; enter its distance when prompted
ros2 run <pkg> robot2
...
```

## `system level programming/`
Separate C exercises from a systems-programming course: a mini shell with background jobs (`mish.c`), directory walker (`printdir.c`), string utilities, and interrupt-driven microcontroller programs (traffic light, LED, snake game).

## Skills shown

`ROS 2 (rclpy)` · `Publish/subscribe design` · `Distributed consensus` · `Multi-agent systems` · `Custom ROS messages` · `Linux` · `C`
