# RoadsterOS

**A real-time operating system design for the next-generation Tesla Roadster, with an interactive simulator.**
Course project for EE463 Operating Systems, King Abdulaziz University, Fall 2026 (Team 04).

**Live simulator:** https://roadsteros.pages.dev

![RoadsterOS home screen](docs/screenshots/01-home.png)

> This is a student design study. It is not affiliated with or endorsed by Tesla, and it is not Tesla software.
> Every timing, size and interface in it is a labelled engineering assumption (evidence class C) unless stated otherwise.
> The car drawing in the simulator is an original illustration.

---

## What the system is

RoadsterOS is a proposed OS architecture for a performance electric car. It keeps safety-critical control
(brakes, steering, traction, aero) completely separate from the screens, the logger and the update client,
so a crash or an attack on the infotainment side can never delay or command an actuator.

![Proposed architecture](docs/figures/architecture.png)

| Part | What it is | Proposed hardware |
|---|---|---|
| **CTRL-A** | Active control channel. A partitioned real-time microkernel with memory protection. Core 0 runs the 13 control tasks; Core 1 runs the gateway, cross-check and services. | 2 cores at 400 MHz, 8 MiB ECC SRAM, 32 MiB flash |
| **CTRL-B** | Identical standby channel. Computes the same outputs, exchanges health every 2 ms, requests takeover after 4 ms of silence. | Same as CTRL-A |
| **Output arbiter** | Lets only one channel drive the actuators at a time. | — |
| **Display computer** | Type-1 hypervisor with two VMs. VM1 (cluster RTOS) draws the two forward displays; VM2 (Linux) runs the center screen, logger, update client and optional AI. Neither VM has a path to the actuators. | 8 GiB DRAM, 64 GiB storage |
| **Buses** | Motion CAN-FD (pedal, brake ECU, steering), aero CAN-FD (fan, wing), Ethernet to the display computer. | — |

### Scheduling on Core 0

- Fixed-priority preemptive scheduling, 1 kHz tick, 13 tasks in 3 criticality classes (hard critical, can degrade, noncritical).
- Response-time analysis including interrupts, context switches (20 µs), blocking under the immediate priority ceiling protocol and 47 µs release jitter.
- **Load 86.024%** (tasks 78.500% + interrupts 3.544% + switches 3.980%). **13 of 13 deadlines met**, confirmed by a 200 ms per-microsecond trace with zero misses.
- If the chip gets hot and every task runs 1.35× slower, demand reaches 113.499% and three tasks fail. A preselected degraded task set brings it back to **95.649%** with every retained task on time.

---

## The six scenarios

Each scenario from the report plays step by step in the simulator, on a top view of the car with the chips, buses and messages animated.

| # | Scenario | What happens | Key result |
|---|---|---|---|
| 1 | Launch and Track Mode | Track request from the center screen passes the gateway, the mode manager and MODE_SUP; rejected if the car is still rolling | Decision in **37.110 ms** |
| 2 | Emergency braking | Pedal interrupt, highest-priority brake job, reserved bus slot, brake ECU | Pedal to brake ECU in **1.917 ms** (job bound 297 µs) |
| 3 | Center screen crashes at 160 km/h | VM2 hangs; the hypervisor resets VM2 only; control loops and the forward displays never stop | 10.7 s screen outage, telemetry buffered in a 256 KiB ring (32 s) |
| 4 | Fan status lost on the aero bus | Three missing 10 ms frames latch fault F4, reduced-grip profile, wing actuator falls back on its own 50 ms timer | F4 at **30 ms**, reduced grip within 35 ms |
| 5 | CPU overload during a logging burst | Offered load 114.824%; admission control (rate limits, interrupt coalescing, log quotas) keeps Core 0 at 86.024% | No deadline missed |
| 6 | Power loss during a software update | Power fails at 3.1 MiB while writing Slot 1; dual boot records with CRC and sequence numbers pick the old image | Car boots 2026.44 safely, update resumes from the 3 MiB checkpoint |

<p>
<img src="docs/screenshots/02-scenario1-track-mode.png" width="49%" alt="Scenario 1 on the car top view">
<img src="docs/screenshots/03-scenario3-screen-crash.png" width="49%" alt="Scenario 3 driver view and outage ring">
</p>
<p>
<img src="docs/screenshots/04-scenario5-cpu-overload.png" width="49%" alt="Scenario 5 load gauge and Gantt chart">
<img src="docs/screenshots/05-scenario6-update-power-loss.png" width="49%" alt="Scenario 6 flash slots and boot records">
</p>

The update and rollback path for Scenario 6:

![Update, interrupted write, trial and rollback](docs/figures/ota-sequence.png)

---

## The simulator

A single self-contained web page (`simulator/index.html`), no build step and no dependencies.

- **Scenarios:** the six scenarios above, with Play, Back, Next and jump-to-time controls (arrow keys work too). Components light up by state, messages move along the buses, and a driver view shows what the forward displays and center screen show at each step.
- **Hardware:** the control board and display computer drawn as chips, with the SRAM, flash, DRAM and storage maps.
- **Timing and numbers:** a live Core 0 Gantt chart (normal, 1.35× slower, degraded), the full response-time table, and a report check that recomputes **47 values from the task set and matches all 47** to the report.

![Hardware view](docs/screenshots/06-hardware.png)
![Timing view](docs/screenshots/07-timing.png)

**Run it:** open https://roadsteros.pages.dev, or download `simulator/index.html` and open it in any browser (works offline; it falls back to system fonts without internet).

---

## What we did

1. **Research and evidence.** Built a feature/evidence matrix from Tesla's Roadster page, classing every claim as A (Roadster-specific Tesla statement), B (analogy from another Tesla model) or C (our engineering assumption). Media reports and AI answers were treated as leads, not facts.
2. **Scope.** Chose the course's Road-ready (Performance) baseline: displays, steer-by-wire yoke, propulsion, battery and thermal, brakes and stability, active aero, the suction fan, Track Mode and telemetry. The Thrust and Rocket cold-gas thruster options are deliberately outside this study.
3. **Architecture.** Dual control channels with an output arbiter, a separate hypervisor-based display computer, and trust boundaries between them.
4. **Real-time scheduling.** Task set, priorities, response-time analysis, priority-ceiling locking, a 200 ms trace and an overload/degraded-mode plan.
5. **Memory and storage.** Static SRAM partitioning (8,192 KiB), flash layout with two firmware slots and a recovery image, display-computer DRAM and storage budgets, telemetry sizing (61,600 B/s, 221.76 MB per hour).
6. **Security and updates.** Threat model, signed A/B updates with checkpoints, trial boots with limited tries, rollback and a security floor raised only after confirmation.
7. **Fault tolerance.** Watchdogs, stale-data detection, channel takeover, degraded profiles and minimal-risk stops.
8. **Deliverables.** A 36-page team report, a 22-slide presentation and this simulator.

---

## Repository layout

```
simulator/index.html     the full interactive simulator (single file)
docs/screenshots/        screenshots of the live simulator
docs/figures/            architecture and update-sequence figures from the report
```

## Team 04

- Abdullah Hassan Almutairi: architecture, security and updates, fault tolerance, HMI and telemetry, Scenarios 3 and 6, the simulator
- Hossam Adel Kaaki
- Abdulrahman Faisal Alhindi

EE463 Operating Systems, King Abdulaziz University, Fall 2026.
