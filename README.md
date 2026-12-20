# Open-baffle speakers

A pair of tall wooden open-baffle speakers my dad and I built, each with an 8-inch full-range driver and a super tweeter on a one-capacitor crossover.

![Crossover wiring](schematics/crossover.svg)

## Design

- **Baffle:** about 30 inches tall, oval, laminated pine and birch, with no box behind it. Sound radiates from the front and back, which gives a wide, open sound. The speakers sit at least about 3 ft from the wall.
- **Main driver:** Lii Audio Fast-8, an 8-inch full-range driver wired straight to the amp with no filter. It covers almost the whole range, including all vocals.
- **Super tweeter:** Monitor Audio C-CAM gold dome, high-passed so it only adds the top octave.
- **Signal chain:** WiiM Ultra streamer → McIntosh C20 tube preamp → Dynaco ST-70 tube amp on its 8 Ω tap.
- **Bass:** a powered subwoofer from the WiiM's sub output, crossed around 80–120 Hz. The WiiM high-passes the mains above that point, which keeps the Fast-8 from over-excursion on an open baffle.

## Parts (per pair)

| Part | Qty | Notes |
|---|---|---|
| Lii Audio Fast-8 full-range driver | 2 | 8-inch |
| Monitor Audio C-CAM gold dome tweeter | 2 | |
| ClarityCap PX 3.3 µF 250 VDC capacitor | 2 | Metallized polypropylene |
| Binding post plate, red and black | 2 | |
| Speaker wire | ~6 ft | |
| Spade connectors, 0.110" and 0.205" | 8 | For the tweeter and driver tabs |
| Optional L-pad: 1.5 Ω and 6.8 Ω, 10 W non-inductive | 2 each | Only if the tweeter sounds too bright |
| Adhesive cable-tie mounts, heat-shrink | as needed | Strain relief |

## Crossover

The Fast-8 runs full range. The tweeter gets a first-order (6 dB/octave) high-pass: one capacitor in series on its + lead.

$$f_c = \frac{1}{2\pi R C} = \frac{1}{2\pi(3.8\ \Omega)(3.3\ \mu\text{F})} \approx 12.7\ \text{kHz}$$

$R \approx 3.8\ \Omega$ is the tweeter's rated resistance, likely its DC resistance, so the real corner lands a little lower.

An optional L-pad turns the tweeter down without moving the crossover point. See [docs/crossover.md](docs/crossover.md) for the math and why it beats a single series resistor.

## Wiring

Both drivers are wired in parallel off the binding posts.

```
ST-70 8Ω (+) ──┬───────────────────────── Fast-8 (+)
               │
               └── 3.3µF ──[1.5Ω]──┬──── Tweeter (+)
                                   │
                                 [6.8Ω]   (optional L-pad)
                                   │
ST-70 8Ω (−) ──────────────────────┴──── Fast-8 (−), Tweeter (−)
```

Without the L-pad, the cap goes straight to the tweeter's +.

## Build

1. **Measure:** DC resistance of all four drivers. Each Fast-8 should read about 6–7 Ω and each tweeter about 3.5–3.8 Ω. The tweeters should match within about 0.2 Ω.
2. **Harness:** solder the cap inline on the tweeter's + wire, heat-shrink the joints, crimp spades onto the driver ends.
3. **Bench test** before mounting: [docs/test-plan.md](docs/test-plan.md).
4. **Finish:** four stain zones (natural blonde, honey-cherry, dark walnut, slate-blue accent), masked and stained one at a time, then a satin clear coat.
5. **Mount:** binding posts at the bottom of the rear, Fast-8 at the top, tweeter below. Fix the cap to the baffle with an adhesive tie mount and add strain relief.
6. **Tune:** listen, try the tweeter wired both ways, add the L-pad only if it's too bright.

Full steps: [docs/build-guide.md](docs/build-guide.md).

## Repo layout

```
README.md
docs/crossover.md      crossover math, L-pad table, amp load
docs/build-guide.md    step-by-step assembly and finishing
docs/test-plan.md      bench test before mounting
schematics/crossover.svg
```

Photos of the build are coming.
