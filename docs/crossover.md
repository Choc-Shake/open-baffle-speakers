# Crossover

The Fast-8 runs full range with no filter. The super tweeter gets a first-order (6 dB/octave) high-pass from one series capacitor.

## Corner frequency

$$f_c = \frac{1}{2\pi R C}$$

| Setup | Load seen by the cap | Corner | Level |
|---|---|---|---|
| Cap only | 3.8 Ω | ≈ 12.7 kHz | 0 dB |
| Cap + 2.2 Ω series | 6.0 Ω | ≈ 8.0 kHz | ≈ −4.0 dB |
| Cap + 1.5 Ω / 6.8 Ω L-pad | ≈ 3.9 Ω | ≈ 12.7 kHz | ≈ −4 dB |

These assume the tweeter is 3.8 Ω. That figure is probably DC resistance; its impedance at 10–20 kHz is higher, so the real corner is somewhat lower. Measure each tweeter and redo the math if it differs.

## Why an L-pad instead of one series resistor

A single 2.2 Ω resistor after the cap raises the cap's load to 6.0 Ω:

$$f_c = \frac{1}{2\pi(6.0\ \Omega)(3.3\ \mu\text{F})} \approx 8.0\ \text{kHz}, \qquad 20\log_{10}\frac{3.8}{6.0} \approx -4.0\ \text{dB}$$

That drags the tweeter almost an octave down, toward the vocal range the Fast-8 is meant to handle alone.

An L-pad uses a series resistor $R_1$ and a shunt resistor $R_2$ across the tweeter, sized so the cap still sees about the tweeter's own impedance $Z$. For a cut of $D$ dB:

$$a = 10^{-D/20}, \qquad R_1 = Z(1-a), \qquad R_2 = \frac{Z\,a}{1-a}$$

For $-4$ dB with $Z = 3.8\ \Omega$: $a \approx 0.63$, $R_1 \approx 1.4\ \Omega$ (use 1.5 Ω), $R_2 \approx 6.5\ \Omega$ (use 6.8 Ω).

Check: $1.5 + (6.8 \parallel 3.8) = 1.5 + 2.44 \approx 3.9\ \Omega$.

| Cut | R1 (series) | R2 (shunt) |
|---|---|---|
| −2 dB | 0.75 Ω | 15 Ω |
| −3 dB | 1.0 Ω | 10 Ω |
| −4 dB | 1.5 Ω | 6.8 Ω |
| −6 dB | 2.0 Ω | 3.9 Ω |

Use 5–10 W non-inductive resistors. Wirewound types add inductance that matters next to a 1.5 Ω value at tweeter frequencies. A resistor can only turn the tweeter down; if it's too quiet, change the cap instead.

## Amp load

The cap's reactance $X_C = \frac{1}{2\pi f C}$ falls as frequency rises (about 2.4 Ω at 20 kHz), so the tweeter branch approaches 4.5 Ω up top and the total load is roughly 3.5–4 Ω. That's fine for an ST-70 on its 8 Ω tap; tube amps cope with low loads, and it's an open circuit that hurts them.

## Polarity

A first-order filter leaves the tweeter about 45° ahead in phase at the corner. Listen with the tweeter wired normally and reversed, and keep whichever sounds smoother.

## Subwoofer and volume

The WiiM's sub output follows the WiiM's volume, while the mains follow the C20's knob. Either leave the C20 at a fixed setting and control volume from the WiiM, or feed the sub from a C20 pre-out and use the sub's own crossover.
