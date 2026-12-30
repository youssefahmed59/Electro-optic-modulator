# Lithium niobate Mach–Zehnder modulator

[Read our report](./Electromagnetics_project.pdf) · [Read the reference paper](./oe-34-7-13111.pdf)

A voltage changes the refractive index of lithium niobate by a tiny amount. How does that small change switch a beam of light from bright to dark?

We followed the light through both arms of a Mach–Zehnder interferometer. The applied field changes the index through the Pockels effect. As the waves travel along the electrodes, their phases drift apart. When they meet again, a relative phase shift of π produces destructive interference at the output of an ideal balanced device.

## Two results worth separating

- **Our simulation.** At 5 V, the peak local index change was about 5.4 × 10⁻⁴. The 7 mm interaction length lets a small change in effective index accumulate into a substantial phase shift.
- **The published device.** The paper reports a bandwidth above 67 GHz. We studied how the buffer layer and electrode geometry bring the microwave phase velocity closer to the optical group velocity. Even at velocity matching, conductor loss still limits the bandwidth.

Start with the field plots and then look at the bandwidth curve. They answer two different questions — how efficiently the device switches and how fast it can do it.
