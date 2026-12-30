![ARDUINO: ZERO TO PROJECTS](assets/banner/banner.svg)

# ARDUINO: ZERO TO PROJECTS
### From Your First LED to Building Intelligent Electronic Systems.

An interactive, beginner-first learning ecosystem built from **Aayushi's real Tinkercad experiments** — verified circuit by circuit, bugs included as lessons. No prior electronics knowledge assumed.

**[▶ Start Learning](00-getting-started/README.md)** · **[Interactive Website](docs/index.html)** *(GitHub Pages: enable Pages → branch → `/docs`)* · **[Smart Home Project](04-integrated-projects/smart-home-monitoring-system/README.md)**

## Who is this for?
Absolute beginners, students, and club learners who want to *understand*, not copy-paste. If you have never seen a breadboard, start at Level 0. If you can blink an LED, jump to the Component Laboratory.

## Learning roadmap
```mermaid
flowchart LR
  L0[Level 0<br/>Electronics Basics] --> L1[Level 1<br/>Component Laboratory<br/>11 experiments]
  L1 --> L2[Level 2<br/>Arduino Programming]
  L2 --> L3[Level 3<br/>Circuit Integration]
  L3 --> L4[Level 4<br/>Smart Home Project]
  L4 --> L5[Level 5<br/>Blocks to C++]
```
| Level | What you gain | Start |
|---|---|---|
| 0 | Voltage, current, breadboard, Arduino Uno, Tinkercad | [Getting Started](00-getting-started/README.md) |
| 1 | 11 individual components, each with simulation + quiz | [Component Laboratory](01-component-laboratory/README.md) |
| 2 | setup/loop, digital & analog I/O, PWM, serial | [Programming](02-arduino-programming/README.md) |
| 3 | Combining sensors, thresholds, debugging systems | [Integration](03-circuit-integration/README.md) |
| 4 | Multi-Sensor Smart Home Monitoring System | [Project](04-integrated-projects/smart-home-monitoring-system/README.md) |
| 5 | Translate blocks ↔ C++ honestly | [Blocks to C++](05-blocks-to-cpp/README.md) |

## Component Laboratory — Aayushi's experiments
| # | Module | Difficulty | Simulation |
|---|---|---|---|
| 01 | [LED Blinking — Three Colours, Three Speeds](01-component-laboratory/01-led-blinking/README.md) | Beginner | [▶ Simulate](https://www.tinkercad.com/things/c0jDq9I8WaG-blink-led?sharecode=tb1hXSAR2NPY1x-9afyBjIgBBvFbA9yMljZ7p3A0c_8) |
| 02 | [DC Motor — Spin and Reverse](01-component-laboratory/02-dc-motor/README.md) | Beginner | [▶ Simulate](https://www.tinkercad.com/things/9MhzYprteAd-dc-motor?sharecode=v2_8fbj4tpFE5uawecLwHA-XuEwqtA1vglFN89tf8ko) |
| 03 | [Push Button Controlling LED — Rebuild Module](01-component-laboratory/03-push-button/README.md) | Beginner | [▶ Simulate](https://www.tinkercad.com/things/bBATPJyMIsE-push-button-control-led?sharecode=61MYYp4BIUYOGDJh__NFi9CX8CcNfzlKf8wFU_NHrdM) |
| 04 | [Servo Motor with Push Button](01-component-laboratory/04-servo-motor/README.md) | Beginner+ | [▶ Simulate](https://www.tinkercad.com/things/7g9gTDh792z-push-button-control-servo-motor?sharecode=Bvehz_KyLVzI-nZ3MJEePe3XZKw1NDKdzmXeo9qhoE8) |
| 05 | [Gas and Smoke Detector (MQ-2) — Raw Readings](01-component-laboratory/05-gas-sensor/README.md) | Beginner+ | [▶ Simulate](https://www.tinkercad.com/things/4MhITNXosI7-gas-and-smoke-sensor?sharecode=slhLJ9gJc2kdhL_atpr6ge8t6HUEnfaMToHOZAWwFcU) |
| 06 | [Ultrasonic Distance Measurement (HC-SR04)](01-component-laboratory/06-ultrasonic-sensor/README.md) | Intermediate | [▶ Simulate](https://www.tinkercad.com/things/82whhRoqQiM-ultrasonic-sensor-for-distance-measurement?sharecode=F7NSRG3mrbBu8qKsrM5OC2usXAXIdIgYpBBk6BW0lQc) |
| 07 | [Automatic Street Light (LDR)](01-component-laboratory/07-ldr-street-light/README.md) | Beginner+ | [▶ Simulate](https://www.tinkercad.com/things/2KJtifQDAIB-automatic-street-light?sharecode=BLCZkitQMhHuc7x08DI2SQelHLupHMMxCN5PbFjVWTY) |
| 08 | [PIR Motion Detector](01-component-laboratory/08-pir-sensor/README.md) | Beginner+ | [▶ Simulate](https://www.tinkercad.com/things/bOS6c39B35c-pir-motion-detector?sharecode=eeh51vyMSG_2zV9-SIxnD4GHA1vQ4RrtbO9af8c_RFM) |
| 09 | [DC Motor with Motor Driver (L293D)](01-component-laboratory/09-motor-driver/README.md) | Intermediate | [▶ Simulate](https://www.tinkercad.com/things/9Fk9RTF3Q6W-dc-motor-with-driver?sharecode=_yC8glXyuCV6Zn2tUB0BuiD0u3QUlbwtyVOKKrVEC14) |
| 10 | [16×2 LCD Display](01-component-laboratory/10-lcd-display/README.md) | Intermediate | [▶ Simulate](https://www.tinkercad.com/things/8t5sepS73Ql-16x2-lcd?sharecode=8Lyty398WOkmm85ypYRC5f9aCBcuI7mwoldIVzOdJiI) |
| 11 | [Potentiometer — Analog Input to PWM Brightness](01-component-laboratory/11-potentiometer/README.md) | Beginner+ | [▶ Simulate](https://www.tinkercad.com/things/coaSvLcDpya-potentiometer?sharecode=bS63e0996dqfhQavDdre1leabCL3BpYgq071ovfB5S4) |

> Honesty note: code modes are mixed (Text C++ and Blocks). Module 03's shared canvas was empty and is documented as a rebuild module. Real bugs found during verification (pin mismatch in 02, undriven LED in 04, shared-pin overwrite in the Smart Home) are kept as debugging lessons.

## Integrated project showcase
**[Multi-Sensor Smart Home Monitoring System](04-integrated-projects/smart-home-monitoring-system/README.md)** — LDR lighting, PIR motion, MQ-2 gas, servo door simulation and 16×2 LCD in one educational Tinkercad simulation. [▶ Simulate](https://www.tinkercad.com/things/j2nBKdFDOFA-multi-sensor-smart-home-monitoring-system?sharecode=1d7zg58IcJM6XY9qPIFBYHqIAecliBQyu4PtRoV5OdU)
*Educational simulation only — not a certified home security system.*

## Programming path
[Level 2](02-arduino-programming/README.md) teaches every core function with syntax, parameters, common errors and a practice task. [Level 5](05-blocks-to-cpp/README.md) maps block logic to C++ side by side.

## Practice & puzzles
MCQs, Circuit Detective, Predict the Output, pin matching and debugging challenges: [06-practice-and-challenges](06-practice-and-challenges/README.md) — or play them interactively on the [website](docs/index.html).

## Learning resources & AI companion
[YouTube library (curation in progress)](07-learning-resources/youtube-resources.md) · [Official documentation](07-learning-resources/official-documentation.md) · [Copyable AI tutor prompts](07-learning-resources/ai-learning-prompts.md)

## Repository structure
```
00-getting-started/        Level 0
01-component-laboratory/   Level 1 — 11 modules, genuine screenshots
02-arduino-programming/    Level 2
03-circuit-integration/    Level 3
04-integrated-projects/     Level 4 — Smart Home
05-blocks-to-cpp/          Level 5
06-practice-and-challenges/
07-learning-resources/
docs/                      Interactive website (GitHub Pages)
assets/                    Banner and diagrams
```

## Progress checklist
- [ ] Level 0 complete
- [ ] All 11 component modules simulated + quizzes attempted
- [ ] Level 2 programming concepts practised
- [ ] Smart Home subsystems explained in my own words
- [ ] One blocks project rewritten in C++

*Ticking a box records activity, not mastery. Mastery is explaining it without looking.*

## Contributing
See [CONTRIBUTING.md](CONTRIBUTING.md). Corrections with evidence (screenshots, datasheets) are especially welcome.

## Author & attribution
Created by **Aayushi** ([@aayushijawla1-dev](https://github.com/aayushijawla1-dev)) as a documented learning journey.
- **Her work:** the Tinkercad experiments and simulations linked throughout.
- **AI-assisted:** documentation structure, explanations, quizzes and website code, verified against her actual circuits on 2026-12-30.
- **External:** official Arduino documentation and any linked videos belong to their creators.
- Resistor values and a few wire endpoints were not readable in captures and are marked as such — never invented.

## License
Final license is Aayushi's choice before publishing. A draft MIT text for code is in [LICENSE-MIT-DRAFT.md](LICENSE-MIT-DRAFT.md); documentation licensing (e.g. CC BY 4.0) to be decided. Third-party materials keep their own licenses.
