<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/logo-dark.png">
    <img src="./assets/logo-light.png" alt="UNICORN Racing" width="300">
  </picture>
</p>

<h3 align="center">Autonomous racing team · HMCLab, UNIST, South Korea</h3>

<p align="center">
  <img alt="RoboRacer 1:10" src="https://img.shields.io/badge/RoboRacer-1%3A10-FF5C6C?style=flat-square">
  <img alt="Rust" src="https://img.shields.io/badge/stack-Rust-B7410E?style=flat-square&logo=rust&logoColor=white">
  <img alt="ROS 2 Jazzy" src="https://img.shields.io/badge/ROS%202-Jazzy-22314E?style=flat-square&logo=ros&logoColor=white">
  <img alt="Isaac Sim" src="https://img.shields.io/badge/sim-Isaac%20Sim%206.2-76B900?style=flat-square&logo=nvidia&logoColor=white">
</p>

<p align="center">
  <a href="https://hmcl-unist.github.io/unicorn-racing/"><b>Blog</b></a>
  &nbsp;·&nbsp;
  <a href="https://hmcl-unist.github.io/"><b>HMCLab</b></a>
</p>

We build and race 1:10-scale autonomous cars (RoboRacer). This organization hosts the team's racing stack and simulation work. Race reports, results and technical notes are on the blog.

<p align="center">
  <img src="./assets/race.gif" alt="Our racing stack overtaking on the simulator, seen in UR Pitwall" width="88%">
  <br><sub>the racing stack on the built-in simulator: localization, planning, overtaking, replayed in UR Pitwall</sub>
</p>

<table>
<tr>
<td width="50%" align="center" valign="top">
  <img src="./assets/slam.gif" alt="2D lidar SLAM building a map in one lap" width="100%"><br>
  <sub><b>lidar2d-slam</b> · a map built in one lap</sub>
</td>
<td width="50%" align="center" valign="top">
  <img src="./assets/sim.gif" alt="racing-sim demo, top view" width="78%"><br>
  <sub><b>ur-isaac</b> · the car in Isaac Sim, 2D lidar in red</sub>
</td>
</tr>
</table>

| | Repository | |
|---|---|---|
| 🏎️ | **[ur-racestack](https://github.com/unicorn-racing/ur-racestack)** | the racing stack in Rust: localization, planning, overtaking, control, a fail-closed drive gate |
| 🏔️ | **[ur-racestack-3d](https://github.com/unicorn-racing/ur-racestack-3d)** · **[ur-globalplan-3d](https://github.com/unicorn-racing/ur-globalplan-3d)** · **[TDF-Loc](https://github.com/unicorn-racing/TDF-Loc)** · **[RA-Track](https://github.com/unicorn-racing/RA-Track)** | the ICRA 2026 3D stack (1st place, ROS 1): 3D raceline on slopes and bridges, slope-aware speed, SQP overtaking, LiDAR-inertial localization on a 3D map, raceline-aware opponent tracking |
| 📡 | **[ur-pit](https://github.com/unicorn-racing/ur-pit)** | UR-Pit, the race-engineering viewer, control board and telemetry suite |
| 🗺️ | **[lidar2d-slam](https://github.com/unicorn-racing/lidar2d-slam)** | 2D lidar SLAM and localization (Cartographer 2D, ported to Rust) |
| 🎮 | **[ur-isaac](https://github.com/unicorn-racing/ur-isaac)** · **[ur-mujoco](https://github.com/unicorn-racing/ur-mujoco)** · **[ur-camera-stack](https://github.com/unicorn-racing/ur-camera-stack)** · **[ur-sim-assets](https://github.com/unicorn-racing/ur-sim-assets)** | UR-Isaac, the car in Isaac Sim with real sensors; UR-Mujoco, the same car on any GPU vendor (MuJoCo), and the lab hall as a digital twin |
| 📈 | **[sim2real](https://github.com/unicorn-racing/sim2real)** | fitting the simulator to the real car |
| 📚 | **[docs](https://github.com/unicorn-racing/docs)** | start here: QUICKSTART and the list of repositories |
| 🤖 | **[roboracer-agent-kit](https://github.com/unicorn-racing/roboracer-agent-kit)** | agent-readable setup skills, tested configs and measured benchmarks for RoboRacer cars (EN/KO) |

<sub>All repositories are public; drivers are forks with a <code>unicorn</code> branch.</sub>
