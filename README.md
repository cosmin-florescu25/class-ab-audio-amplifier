# Class AB Audio Amplifier (4 Stages)

A complete Class AB audio power amplifier project: from schematic design and LTspice simulation to a physical build tested on a breadboard and driven from a laptop.

---

## About the project

I wanted to build a working audio amplifier using discrete transistors and easy-to-find components. The whole circuit is designed to run from a single 5 V supply (plus batteries for the input stage) and to drive a standard 8 Ω speaker.

The signal comes straight from the laptop's headphone jack. Since the source is stereo, I combined the left and right channels through 1 kΩ resistors to get a clean mono signal before amplification.

---

## How it works (the 4 stages)

1. **Op-amp buffer / voltage follower (LM358):**  
   Its high input impedance protects the laptop's audio output and picks up the signal without loading it.
2. **Common-emitter preamplifier (2N2222):**  
   Transistor Q1 increases the signal amplitude (voltage gain of about −9) and inverts it. Coupling capacitors block the DC component so that only the audio signal passes through.
3. **Driver and bias network:**  
   Transistor Q2 acts as a current source, while two series diodes provide a voltage drop of about 1.2–1.35 V. This keeps the output transistors slightly conducting and minimises crossover distortion.
4. **Push-pull output stage (2N2222 + 2N2907):**  
   The two transistors work in turns: the NPN handles the positive half-cycle and the PNP the negative half-cycle. Both are in common-collector configuration to deliver the current needed by the 8 Ω speaker through the 220 µF output capacitor.

---

## What I learned / practical problems solved

- **Headphone cable wires:** After cutting the jack cable, there was no signal at all, because the wires were coated with an insulating enamel layer. I had to burn it off with a lighter and solder to get proper contact.
- **Hum and background noise:** I reduced the parasitic hum by adding extra filtering/decoupling capacitors (2 × 100 nF in parallel) directly to ground.
- **Balanced quiescent point:** In the DC operating-point simulation (`.op`), the voltage at the output stage's emitters came out at about 2.34 V, close to half the supply (Vcc/2), which allows the signal to swing symmetrically.

---

## Repository contents

- `AmplificatorAudio.asc` – Full schematic, ready to run in LTspice.
- `Proiect.pdf` – Original project report (in Romanian) with calculations, component costs and plots.
- `assets/` – Photos of the breadboard build and oscilloscope/simulation captures.
