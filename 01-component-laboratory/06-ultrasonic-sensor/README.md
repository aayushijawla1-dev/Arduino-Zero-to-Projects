# 06 · Ultrasonic Distance Measurement (HC-SR04)

**Difficulty:** Intermediate · **Estimated time:** ~50 minutes *(estimate)* · **Level 1 — Component Laboratory**

← [Previous](../05-gas-sensor/README.md) · [All modules](../README.md) · [Next →](../07-ldr-street-light/README.md)

## Learning objectives
- Explain what this component does and where it is used.
- Identify its pins and wire it safely.
- Run Aayushi's Tinkercad simulation and predict its behaviour.
- Debug the five classic mistakes below.

## A · Introduction
The HC-SR04 measures distance with sound: parking sensors, robot obstacle avoidance, liquid levels.

## B · Internal working
Trig fires a 40 kHz burst; Echo stays HIGH for the round-trip time. Distance = time × speed of sound ÷ 2. In code, `duration / 58.0` gives centimetres.

## C · Component identification
- VCC → 5 V
- Trig → pin 9 (output)
- Echo → pin 8 (input)
- GND → GND

## D · Circuit connections (verified from Aayushi's copied project)
<a href="circuit.png"><img src="circuit.png" width="100%" alt="Genuine Tinkercad capture of this circuit"></a>

> 📸 Complete circuit — full Arduino, all components and wires visible. Click to view full-size.

- HC-SR04 VCC 5 V, Trig D9, Echo D8, GND
- Red LED → pin 11 via resistor to GND

## E · Programming logic (verified)
<a href="code.png"><img src="code.png" width="100%" alt="Genuine Tinkercad capture of the code/blocks"></a>

Text C++ (verified): trig pulse 2 µs LOW / 10 µs HIGH, `duration = pulseIn(echo)`, `distance = duration/58.0`, print. Distance < 15 cm: LED on. 15–30 cm: blink 50×500 ms. Else off. `delay(100)`.

## F · How to test
Open the [Tinkercad simulation](https://www.tinkercad.com/things/82whhRoqQiM-ultrasonic-sensor-for-distance-measurement?sharecode=F7NSRG3mrbBu8qKsrM5OC2usXAXIdIgYpBBk6BW0lQc) and press **Start Simulation**. Move the simulated obstacle: far = LED off, mid = blinking, close = solid on. Serial prints distance.

## G · Troubleshooting — five classic mistakes
1. Distance always 0 — Trig/Echo swapped.
2. Wild readings — Echo pin not set INPUT.
3. LED logic inverted — comparison direction wrong.
4. Blink blocks sensing — long blink loop delays next measurement (real design trade-off).
5. cm vs inches confusion — /58 is cm, /148 is inches.

## H · Knowledge check

**MCQ 1. Echo pulse length represents…**
- A. Voltage
- B. Round-trip time of sound
- C. Resistance
- D. Angle

<details><summary>Answer</summary>

**B** — Longer time = farther object.
</details>

**MCQ 2. Trig and Echo in this build are…**
- A. D8/D9
- B. D9/D8
- C. A0/A1
- D. D11/D9

<details><summary>Answer</summary>

**B** — Trig D9, Echo D8 (verified).
</details>

**MCQ 3. `duration/58.0` gives distance in…**
- A. Metres
- B. Centimetres
- C. Inches
- D. Seconds

<details><summary>Answer</summary>

**B** — Standard HC-SR04 conversion.
</details>

**Think 1. Why divide by 2 in the physics (hidden inside /58)?**

<details><summary>Answer</summary>

Sound travels to the object and back; we want one-way distance.
</details>

**Think 2. Why can the 15–30 cm blink make the sensor feel unresponsive?**

<details><summary>Answer</summary>

50 blinks × 1 s blocks new measurements — blocking code trade-off.
</details>

**Debugging challenge. Distance prints correctly but LED never reacts. Where do you look first?**

<details><summary>Answer</summary>

The threshold comparisons and LED pin (11) — sensing works, output logic is the suspect half.
</details>

## I · Mini challenge
Add a second zone colour, or print 'TOO CLOSE' under 10 cm.

## J · Learning links
- ▶ [Aayushi's Tinkercad simulation](https://www.tinkercad.com/things/82whhRoqQiM-ultrasonic-sensor-for-distance-measurement?sharecode=F7NSRG3mrbBu8qKsrM5OC2usXAXIdIgYpBBk6BW0lQc)
- [Arduino Language Reference](https://www.arduino.cc/reference/en/)
- [digitalWrite() — official Arduino documentation](https://docs.arduino.cc/language-reference/en/functions/digital-io/digitalwrite)
- YouTube: see the [curated library](../../07-learning-resources/youtube-resources.md) *(curation in progress — no unverified links)*
- Copyable AI prompt: `Explain Ultrasonic Distance Measurement (HC-SR04) to me as if I have never studied electronics. Start with appearance, internal working, pins, Arduino connections and real-world uses. Use analogies and end with 3 questions for me.`

## Completion checklist
- [ ] I can explain this component without looking.
- [ ] I ran the simulation and predicted behaviour before pressing start.
- [ ] I answered the knowledge check.
- [ ] I attempted the mini challenge.

← [Previous](../05-gas-sensor/README.md) · [Next →](../07-ldr-street-light/README.md)
