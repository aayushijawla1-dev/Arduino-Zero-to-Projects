# Level 4 · Multi-Sensor Smart Home Monitoring System
← [Level 3](../../03-circuit-integration/README.md) · **Next →** [Level 5](../../05-blocks-to-cpp/README.md)

> **Educational Tinkercad simulation only — not a real or certified home security system.** Sensor values are simulated and uncalibrated.

▶ [Open Aayushi's simulation](https://www.tinkercad.com/things/j2nBKdFDOFA-multi-sensor-smart-home-monitoring-system?sharecode=1d7zg58IcJM6XY9qPIFBYHqIAecliBQyu4PtRoV5OdU)

<a href="circuit.png"><img src="circuit.png" width="100%" alt="Genuine capture of the integrated circuit"></a>

> 📸 Complete circuit — full Arduino, all components and wires visible. Click to view full-size.
<a href="code.png"><img src="code.png" width="100%" alt="Genuine capture of the block program"></a>

## Problem & objectives
Combine five subsystems learned individually into one monitoring system: automatic lighting, motion detection, gas sensing, a servo door simulation, and an LCD status display.

## Components (verified)
Arduino Uno, breadboard, 16×2 LCD, micro servo, PIR sensor, MQ-2 gas sensor, potentiometer, resistors, LED. (LDR position was not readable in the capture; its code pin is A0.)

## Verified pin map (from block code)
| Subsystem | Pin |
|---|---|
| LDR (light) | A0 |
| PIR (motion) | D3 |
| Gas sensor | A1 |
| Servo (door) | D4 |
| Shared output (light/motion indicator) | D2 |
| LCD RS/E/DB4/DB5/DB6/DB7 | 10 / 5 / 6 / 7 / 8 / 9 |

## How the blocks behave (verified)
1. **Lighting:** LDR ≤ 255 → pin 2 HIGH, else LOW.
2. **Motion:** PIR = 1 → pin 2 HIGH, else LOW. ⚠️ **Shared-pin bug:** this runs after the LDR check and overwrites its result — pin 2 ends up reflecting motion only. Real lesson: one output, one decision point.
3. **Gas:** value printed to serial; gas < 150 → servo 0°, else servo 90° (door simulation opens on high gas — discuss: is that the safe direction?).
4. **LCD:** currently prints placeholder text (`---`, `---|||||||-----`), not sensor values — the display subsystem is wired but unfinished.

```mermaid
flowchart TD
  LDR[LDR A0] --> C1{<=255?} --> P2[Pin 2]
  PIR[PIR D3] --> C2{motion?} --> P2
  GAS[Gas A1] --> C3{<150?} --> SV[Servo D4: 0 or 90 deg]
  GAS --> SER[Serial print]
  LCD[LCD: placeholder text]
```

## Testing procedure
Start simulation. Vary light, trigger PIR, raise gas slider one at a time. Predict pin 2, servo and serial output *before* each change. Observe the pin-2 overwrite with your own eyes.

## Troubleshooting
- Light logic seems ignored → shared pin 2 overwrite (above).
- LCD shows dashes → placeholder strings; print variables instead.
- Servo moves at surprising gas level → threshold 150 vs your observed baseline.
- Subsystems interfere → test one at a time (Level 3 rule).

## Improvements to build next
1. Single decision block for pin 2 (light OR motion).
2. LCD shows real LDR/gas values.
3. Gas alarm LED/buzzer with baseline-justified threshold.
4. Rewrite in Text C++ (Level 5) with non-blocking timing.

## Checklist
- [ ] I can trace each subsystem from sensor to output.
- [ ] I can explain the pin-2 bug and its fix.
- [ ] I know why this must never be claimed as a real security system.
