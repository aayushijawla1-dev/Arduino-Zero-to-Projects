<div align="center">

![ARDUINO: ZERO TO PROJECTS — From Your First LED to Building Intelligent Electronic Systems.](assets/banner/banner.svg)

# ⚡ ARDUINO: ZERO TO PROJECTS

### From Your First LED to Building Intelligent Electronic Systems.

**Never touched a breadboard? Perfect. Start at zero, simulate every circuit, and end by building a multi-sensor smart home — understanding every wire on the way.**

[![Component modules](https://img.shields.io/badge/Component%20modules-11-1256a0?style=for-the-badge)](01-component-laboratory/README.md)
[![Tinkercad simulations](https://img.shields.io/badge/Tinkercad%20simulations-12-0b2a52?style=for-the-badge)](#-the-component-laboratory)
[![Levels](https://img.shields.io/badge/Levels-0%E2%80%935-39c2d7?style=for-the-badge)](#-your-journey)
[![Board](https://img.shields.io/badge/Board-Arduino%20Uno-1256a0?style=for-the-badge)](00-getting-started/arduino-introduction.md)
[![Code](https://img.shields.io/badge/Code-Blocks%20%2B%20C%2B%2B-0b2a52?style=for-the-badge)](05-blocks-to-cpp/README.md)

### 🚀 [Start at Level 0](00-getting-started/README.md) &nbsp;·&nbsp; 🔬 [Open the Component Lab](01-component-laboratory/README.md) &nbsp;·&nbsp; 🎮 [Try the Interactive Website](docs/index.html) &nbsp;·&nbsp; 🏠 [Smart Home Project](04-integrated-projects/smart-home-monitoring-system/README.md)

<sub>🎮 Interactive website lives in [`docs/`](docs/index.html) — GitHub Pages link coming once Pages is enabled (Settings → Pages → branch → `/docs`).</sub>

</div>

---

> 💡 **Built from real experiments, not copy-paste.** Every circuit here is one of Aayushi's actual Tinkercad simulations — opened, verified wire by wire, and documented honestly. Real bugs stayed in, as debugging lessons.

## 🎯 Who this is for — and who it's not

| ✅ This is for you if… | 🚫 Skip it if… |
|---|---|
| You've never studied electronics | You want ready-made code to submit without understanding |
| You learn by simulating, breaking, fixing | You need certified/safety-critical hardware designs |
| You're a student or club learner starting Arduino | You already design PCBs and want advanced theory |
| You want blocks **and** the path to real C++ | You want a project with no questions asked of you |

## 🧭 How to use this repo (3 steps)

1. **📖 Read one module** — plain-English first, technical depth second. Every module ends with a knowledge check.
2. **▶️ Run the simulation** — click *Simulate*, change values, break things safely. No hardware needed.
3. **🧩 Test yourself** — quizzes, Circuit Detective, mini-challenges. Then mark progress on the [interactive website](docs/index.html).

## 🗺️ Your journey

```mermaid
flowchart LR
    L0["🌱 LEVEL 0<br/>Electronics Basics<br/><i>voltage · breadboard · Uno</i>"] --> L1["🔬 LEVEL 1<br/>Component Laboratory<br/><i>11 real experiments</i>"]
    L1 --> L2["💻 LEVEL 2<br/>Arduino Programming<br/><i>setup/loop · I/O · PWM</i>"]
    L2 --> L3["🧩 LEVEL 3<br/>Circuit Integration<br/><i>sensors working together</i>"]
    L3 --> L4["🏠 LEVEL 4<br/>Smart Home Project<br/><i>5 subsystems, one system</i>"]
    L4 --> L5["🚀 LEVEL 5<br/>Blocks → C++<br/><i>write real code</i>"]
    style L0 fill:#e8f6fa,stroke:#39c2d7,stroke-width:2px,color:#0b2a52
    style L1 fill:#d7f1fa,stroke:#1256a0,stroke-width:2px,color:#0b2a52
    style L2 fill:#e8f6fa,stroke:#39c2d7,stroke-width:2px,color:#0b2a52
    style L3 fill:#d7f1fa,stroke:#1256a0,stroke-width:2px,color:#0b2a52
    style L4 fill:#0b2a52,stroke:#39c2d7,stroke-width:2px,color:#ffffff
    style L5 fill:#1256a0,stroke:#7ee0f2,stroke-width:2px,color:#ffffff
```

| Level | You will build / understand | Start |
|---|---|---|
| 🌱 **0 · Basics** | What voltage, current and resistance actually mean; breadboard; Arduino Uno pins; first Tinkercad run | [Getting Started](00-getting-started/README.md) |
| 🔬 **1 · Component Lab** | 11 components, one at a time — LED to LCD, each simulated + quizzed | [Component Laboratory](01-component-laboratory/README.md) |
| 💻 **2 · Programming** | `setup()`/`loop()`, digital & analog I/O, PWM, serial — every function, no hand-waving | [Programming](02-arduino-programming/README.md) |
| 🧩 **3 · Integration** | Multiple sensors, thresholds, conditional logic, debugging a *system* | [Integration](03-circuit-integration/README.md) |
| 🏠 **4 · Smart Home** | LDR + PIR + MQ-2 + ultrasonic/servo + LCD in one integrated simulation | [Smart Home](04-integrated-projects/smart-home-monitoring-system/README.md) |
| 🚀 **5 · Blocks → C++** | Translate your own block logic into Arduino C++, side by side | [Blocks to C++](05-blocks-to-cpp/README.md) |

## 🔬 The Component Laboratory

Eleven experiments. Eleven genuine screenshots. Click a circuit to open its module, or hit **▶ Simulate** to run it yourself.

<table>
<tr>
<td align="center" width="50%">
<a href="01-component-laboratory/01-led-blinking/README.md"><img src="01-component-laboratory/01-led-blinking/circuit.png" width="400" alt="LED blinking circuit in Tinkercad"></a><br>
<b>01 · LED Blinking</b><br>
Three colours, three speeds — your first output pin.<br>
<code>Text C++</code> · Beginner<br>
<a href="01-component-laboratory/01-led-blinking/README.md">📖 Module</a> · <a href="https://www.tinkercad.com/things/c0jDq9I8WaG-blink-led?sharecode=tb1hXSAR2NPY1x-9afyBjIgBBvFbA9yMljZ7p3A0c_8">▶ Simulate</a>
</td>
<td align="center" width="50%">
<a href="01-component-laboratory/02-dc-motor/README.md"><img src="01-component-laboratory/02-dc-motor/circuit.png" width="400" alt="DC motor circuit in Tinkercad"></a><br>
<b>02 · DC Motor</b><br>
Spin and reverse — plus a real pin-mismatch bug to hunt.<br>
<code>Text C++</code> · Beginner<br>
<a href="01-component-laboratory/02-dc-motor/README.md">📖 Module</a> · <a href="https://www.tinkercad.com/things/9MhzYprteAd-dc-motor?sharecode=v2_8fbj4tpFE5uawecLwHA-XuEwqtA1vglFN89tf8ko">▶ Simulate</a>
</td>
</tr>
<tr>
<td align="center" width="50%">
<a href="01-component-laboratory/03-push-button/README.md"><img src="01-component-laboratory/03-push-button/circuit.png" width="400" alt="Push button module — empty Tinkercad canvas, rebuild guide"></a><br>
<b>03 · Push Button + LED</b><br>
⚠️ Empty canvas — an honest rebuild-from-scratch module.<br>
<code>Empty · Rebuild</code> · Beginner<br>
<a href="01-component-laboratory/03-push-button/README.md">📖 Module</a> · <a href="https://www.tinkercad.com/things/bBATPJyMIsE-push-button-control-led?sharecode=61MYYp4BIUYOGDJh__NFi9CX8CcNfzlKf8wFU_NHrdM">▶ Simulate</a>
</td>
<td align="center" width="50%">
<a href="01-component-laboratory/04-servo-motor/README.md"><img src="01-component-laboratory/04-servo-motor/circuit.png" width="400" alt="Servo motor with push button circuit in Tinkercad"></a><br>
<b>04 · Servo + Push Button</b><br>
Press → 90°. Release → 0°. Precise angle control.<br>
<code>Blocks</code> · Beginner+<br>
<a href="01-component-laboratory/04-servo-motor/README.md">📖 Module</a> · <a href="https://www.tinkercad.com/things/7g9gTDh792z-push-button-control-servo-motor?sharecode=Bvehz_KyLVzI-nZ3MJEePe3XZKw1NDKdzmXeo9qhoE8">▶ Simulate</a>
</td>
</tr>
<tr>
<td align="center" width="50%">
<a href="01-component-laboratory/05-gas-sensor/README.md"><img src="01-component-laboratory/05-gas-sensor/circuit.png" width="400" alt="MQ-2 gas and smoke sensor circuit in Tinkercad"></a><br>
<b>05 · Gas &amp; Smoke (MQ-2)</b><br>
Raw analog readings first — alarms come later, honestly.<br>
<code>Blocks</code> · Beginner+<br>
<a href="01-component-laboratory/05-gas-sensor/README.md">📖 Module</a> · <a href="https://www.tinkercad.com/things/4MhITNXosI7-gas-and-smoke-sensor?sharecode=slhLJ9gJc2kdhL_atpr6ge8t6HUEnfaMToHOZAWwFcU">▶ Simulate</a>
</td>
<td align="center" width="50%">
<a href="01-component-laboratory/06-ultrasonic-sensor/README.md"><img src="01-component-laboratory/06-ultrasonic-sensor/circuit.png" width="400" alt="Ultrasonic HC-SR04 distance measurement circuit in Tinkercad"></a><br>
<b>06 · Ultrasonic (HC-SR04)</b><br>
Measure distance with sound; LED reacts by range.<br>
<code>Text C++</code> · Intermediate<br>
<a href="01-component-laboratory/06-ultrasonic-sensor/README.md">📖 Module</a> · <a href="https://www.tinkercad.com/things/82whhRoqQiM-ultrasonic-sensor-for-distance-measurement?sharecode=F7NSRG3mrbBu8qKsrM5OC2usXAXIdIgYpBBk6BW0lQc">▶ Simulate</a>
</td>
</tr>
<tr>
<td align="center" width="50%">
<a href="01-component-laboratory/07-ldr-street-light/README.md"><img src="01-component-laboratory/07-ldr-street-light/circuit.png" width="400" alt="Automatic street light LDR circuit in Tinkercad"></a><br>
<b>07 · Automatic Street Light</b><br>
LDR senses darkness; LED switches itself on.<br>
<code>Text C++</code> · Beginner+<br>
<a href="01-component-laboratory/07-ldr-street-light/README.md">📖 Module</a> · <a href="https://www.tinkercad.com/things/2KJtifQDAIB-automatic-street-light?sharecode=BLCZkitQMhHuc7x08DI2SQelHLupHMMxCN5PbFjVWTY">▶ Simulate</a>
</td>
<td align="center" width="50%">
<a href="01-component-laboratory/08-pir-sensor/README.md"><img src="01-component-laboratory/08-pir-sensor/circuit.png" width="400" alt="PIR motion detector circuit in Tinkercad"></a><br>
<b>08 · PIR Motion Detector</b><br>
Motion → green. Stillness → red. Digital sensing.<br>
<code>Text C++</code> · Beginner+<br>
<a href="01-component-laboratory/08-pir-sensor/README.md">📖 Module</a> · <a href="https://www.tinkercad.com/things/bOS6c39B35c-pir-motion-detector?sharecode=eeh51vyMSG_2zV9-SIxnD4GHA1vQ4RrtbO9af8c_RFM">▶ Simulate</a>
</td>
</tr>
<tr>
<td align="center" width="50%">
<a href="01-component-laboratory/09-motor-driver/README.md"><img src="01-component-laboratory/09-motor-driver/circuit.png" width="400" alt="DC motor with L293D motor driver circuit in Tinkercad"></a><br>
<b>09 · Motor Driver (L293D)</b><br>
Why motors need a driver — direction flips every 2 s.<br>
<code>Blocks</code> · Intermediate<br>
<a href="01-component-laboratory/09-motor-driver/README.md">📖 Module</a> · <a href="https://www.tinkercad.com/things/9Fk9RTF3Q6W-dc-motor-with-driver?sharecode=_yC8glXyuCV6Zn2tUB0BuiD0u3QUlbwtyVOKKrVEC14">▶ Simulate</a>
</td>
<td align="center" width="50%">
<a href="01-component-laboratory/10-lcd-display/README.md"><img src="01-component-laboratory/10-lcd-display/circuit.png" width="400" alt="16 by 2 LCD display circuit in Tinkercad"></a><br>
<b>10 · 16×2 LCD Display</b><br>
Sixteen pins, two lines of text, one contrast knob.<br>
<code>Text C++</code> · Intermediate<br>
<a href="01-component-laboratory/10-lcd-display/README.md">📖 Module</a> · <a href="https://www.tinkercad.com/things/8t5sepS73Ql-16x2-lcd?sharecode=8Lyty398WOkmm85ypYRC5f9aCBcuI7mwoldIVzOdJiI">▶ Simulate</a>
</td>
</tr>
<tr>
<td align="center" width="50%">
<a href="01-component-laboratory/11-potentiometer/README.md"><img src="01-component-laboratory/11-potentiometer/circuit.png" width="400" alt="Potentiometer controlling LED brightness circuit in Tinkercad"></a><br>
<b>11 · Potentiometer</b><br>
Turn the knob, map 0–1023 to PWM brightness.<br>
<code>Blocks</code> · Beginner+<br>
<a href="01-component-laboratory/11-potentiometer/README.md">📖 Module</a> · <a href="https://www.tinkercad.com/things/coaSvLcDpya-potentiometer?sharecode=bS63e0996dqfhQavDdre1leabCL3BpYgq071ovfB5S4">▶ Simulate</a>
</td>
<td align="center" width="50%">
<b>🏁 Finished all 11?</b><br><br>
You now own every building block of the final project.<br><br>
<a href="#-the-final-build--multi-sensor-smart-home">🏠 See the Smart Home ↓</a>
</td>
</tr>
</table>

> 🔎 **Honesty note:** code modes are genuinely mixed — some experiments are Text C++, some are Blocks, and Module 03's shared canvas was empty, so it's a rebuild guide, not a finished experiment. Real bugs found in verification (pin mismatch in 02, an undriven LED in 04, a shared-pin overwrite in the Smart Home) are kept as debugging lessons, not hidden.

## 🏠 The final build — Multi-Sensor Smart Home

<div align="center">

<a href="04-integrated-projects/smart-home-monitoring-system/README.md"><img src="04-integrated-projects/smart-home-monitoring-system/circuit.png" width="100%" alt="Multi-Sensor Smart Home Monitoring System circuit in Tinkercad"></a>

**[📖 Read the project](04-integrated-projects/smart-home-monitoring-system/README.md)** &nbsp;·&nbsp; **[▶ Simulate it live](https://www.tinkercad.com/things/j2nBKdFDOFA-multi-sensor-smart-home-monitoring-system?sharecode=1d7zg58IcJM6XY9qPIFBYHqIAecliBQyu4PtRoV5OdU)** &nbsp;·&nbsp; <code>Blocks</code>

</div>

Five subsystems, one system — every part is a module you already built:

| Subsystem | From module | What it does |
|---|---|---|
| 💡 Automatic lighting | 07 · LDR | Lights respond to darkness |
| 🚶 Motion detection | 08 · PIR | Detects movement in the room |
| 🚪 Door simulation | 06 + 04 · Ultrasonic + Servo | Opens as something approaches |
| 💨 Gas monitoring | 05 · MQ-2 | Watches gas/smoke sensor readings |
| 🖥️ Status display | 10 · LCD | Shows system status on 16×2 |

> ⚠️ Educational Tinkercad simulation only — **not** a certified home security system. Sensor behaviour in simulation is not a safety guarantee in real life.

## 🎮 Practice like a game, learn like an engineer

The [interactive website](docs/index.html) turns this repo into a playable course — no install, works on mobile:

- 🧠 **MCQ quizzes** with instant feedback, explanations, score and retry
- 🔍 **Circuit Detective** — spot the wrong wire, the dead LED, the silent motor
- 🔮 **Predict the Output** — read the logic, call the behaviour before running it
- 📌 **Pin-matching & debugging challenges** for every component
- 🔎 **Search** across modules and the troubleshooting knowledge base
- 📈 **Progress tracking** in your browser (`localStorage` — this device only, no fake sync claims)

Prefer reading? The same challenges live in [06-practice-and-challenges](06-practice-and-challenges/README.md): [MCQs](06-practice-and-challenges/mcqs.md) · [Circuit puzzles](06-practice-and-challenges/circuit-puzzles.md) · [Debugging](06-practice-and-challenges/debugging-challenges.md) · [Modifications](06-practice-and-challenges/modification-challenges.md).

## 🧱 Blocks → C++ : the honest path

Blocks got these circuits working. C++ is where you go next — and this repo doesn't pretend otherwise.

[Level 2](02-arduino-programming/README.md) teaches each core function properly: syntax, parameters, common errors, a practice task. [Level 5](05-blocks-to-cpp/README.md) then maps **your own block logic** to C++ side by side — `read pin` → `digitalRead()`, condition blocks → `if/else`, brightness → `analogWrite()` (PWM, not true analog voltage).

## 📚 Resources & your AI tutor

- 🎬 [YouTube learning library](07-learning-resources/youtube-resources.md) — curated per module *(curation in progress; only verified links are listed)*
- 📘 [Official documentation](07-learning-resources/official-documentation.md) — Arduino references first
- 🤖 [Copyable AI tutor prompts](07-learning-resources/ai-learning-prompts.md) — paste into [ChatGPT](https://chatgpt.com/) and learn any component step by step

## 🗂️ Repo map

<details>
<summary><b>Expand the full structure</b></summary>

```
00-getting-started/          🌱 Level 0 — electronics, Uno, breadboard, Tinkercad
01-component-laboratory/     🔬 Level 1 — 11 modules, genuine circuit + code screenshots
02-arduino-programming/      💻 Level 2 — core functions, I/O, PWM, serial
03-circuit-integration/      🧩 Level 3 — combining components
04-integrated-projects/      🏠 Level 4 — Multi-Sensor Smart Home
05-blocks-to-cpp/            🚀 Level 5 — side-by-side conversion
06-practice-and-challenges/  🎮 MCQs, puzzles, debugging, modifications
07-learning-resources/       📚 Videos, official docs, AI prompts
docs/                        🎮 Interactive website (GitHub Pages)
assets/                      🎨 Banner and diagrams
```

</details>

## ✅ Progress checklist

<details>
<summary><b>Track your journey</b> — tick as you go</summary>

- [ ] 🌱 Level 0 complete — I can explain voltage, current, resistance
- [ ] 🔬 All 11 component modules simulated + quizzes attempted
- [ ] 🛠️ Module 03 rebuilt from scratch by my own hands
- [ ] 💻 Level 2 programming concepts practised
- [ ] 🏠 Smart Home subsystems explained in my own words
- [ ] 🚀 One blocks project rewritten in C++

*Ticking a box records activity, not mastery. Mastery is explaining it without looking.*

</details>

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Corrections with evidence — screenshots, datasheets, a reproduced simulation — are especially welcome. Found a bug in a circuit? That's a contribution, not an embarrassment: this repo keeps its bugs visible.

## 👩‍💻 Author & attribution

Created by **Aayushi** ([@aayushijawla1-dev](https://github.com/aayushijawla1-dev)) as a documented learning journey from zero electronics upward.

- **Her work:** the Tinkercad experiments and simulations linked throughout.
- **AI-assisted:** documentation structure, explanations, quizzes and website code — verified against her actual circuits on 2026-12-30.
- **External:** official Arduino documentation and any linked videos belong to their creators.
- Resistor values and a few wire endpoints were not readable in captures and are marked as such — never invented.

## 📄 License

Final license is Aayushi's choice before publishing. A draft MIT text for code is in [LICENSE-MIT-DRAFT.md](LICENSE-MIT-DRAFT.md); documentation licensing (e.g. CC BY 4.0) is still to be decided. Third-party materials keep their own licenses.

---

<div align="center">

**🌱 Zero is not a disadvantage. Zero is the starting line.**

[🚀 Start at Level 0](00-getting-started/README.md) · [🔬 Component Lab](01-component-laboratory/README.md) · [🎮 Interactive Website](docs/index.html)

</div>
