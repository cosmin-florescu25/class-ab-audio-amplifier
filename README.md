# Class AB Audio Amplifier

A four stage Class AB audio power amplifier, designed and simulated in LTspice, then built on a breadboard and driven from a laptop. The parts cost about 100 RON.

![The full build: the LM358 buffer on the lower board, the gain and power stages on the upper one](Poze/1.jpeg)

## Demo

* [Demo 1](Video/demo1.mp4)
* [Demo 2](Video/demo2.mp4)

## About the project

I wanted to build a working audio amplifier using discrete transistors and components that are easy to find. The circuit runs from a single 5 V supply, plus batteries for the input stage, and drives a standard 8 Ω speaker.

The signal comes straight from the laptop's headphone jack. Since the source is stereo, I combined the left and right channels through 1 kΩ resistors to get a clean mono signal before amplification.

## How it works

1. **Buffer (LM358).** Its high input impedance picks up the signal without loading the laptop's audio output.
2. **Preamplifier (2N2222, common emitter).** It inverts the signal and, together with the driver, provides the voltage gain. Coupling capacitors block the DC component, so only the audio passes through.
3. **Driver and bias (2N2222 and two diodes).** Q2 acts as a current source. The two diodes keep the output transistors slightly on, which reduces crossover distortion.
4. **Output stage (2N2222 and 2N2907, push pull).** The NPN handles the positive half cycle and the PNP the negative one. The speaker is driven through a 220 µF output capacitor.

![The gain and power stages up close](Poze/4.jpeg)

## Simulation results

| Check | Result |
| --- | --- |
| Voltage at the output node | 2.34 V, close to half of the 5 V supply, so the signal can swing symmetrically |
| Voltage between the bases of the output transistors | 1.35 V, enough to keep both slightly on |
| AC input levels tested | 0.01, 0.05, 0.10 and 0.20 V at 1 kHz |

The plots are in `Project.pdf`.

## Problems I solved

* **No signal at all.** After I cut the headphone cable, nothing came through, because the wires were coated with an insulating enamel layer. I burned it off with a lighter and soldered the wires.
* **Background hum.** I reduced it by adding two 100 nF ceramic capacitors in parallel, straight to ground.

## What happens when a part degrades

For every stage, the report also describes the effect of a degraded component. For example, worn bias diodes bring the crossover distortion back, and a degraded output capacitor loses the bass.

## Files

* `AudioAmplifier.asc`: the full schematic, ready to run in LTspice
* `Project.pdf`: the full report, with the bill of materials and the simulations
* `Poze/`: photos of the breadboard build
* `Video/`: demo clips
