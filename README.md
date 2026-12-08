# Curl Noise from Scratch (TouchDesigner POPs)

![Particles moved by curl noise](preview.jpg)

A small TouchDesigner project that builds curl noise by hand with POPs, instead of using a ready-made one. It is the project file for a step-by-step video tutorial:

**Video: https://youtu.be/9d7vjI9AuKE**

Open `curl_noise_from_scratch.toe` in a build of TouchDesigner that has POPs. The file was saved with build 2025.33230 on macOS.

## The idea

Take two different noise fields, `f` and `g`. At every point, take the gradient of each one. The cross product of the two gradients is used as the velocity:

```
v = ∇f × ∇g
```

This field has zero divergence, so the particles never gather into clumps and never leave holes.

## Network

```
sphere1 → particle1 → noise1 → noise2 → mathmix1 → null1
              ↑                                      │
              └──────── Target Feedback Loop POP ────┘

null1 → geo1 (In POP inside, Point Sprite MAT) → render1 → out1
                                        cam1 ───────┘
```

| Node | Type | Settings |
| --- | --- | --- |
| `sphere1` | Sphere POP | Radius 0.5, Frequency 30 |
| `particle1` | Particle POP | Birth Rate 40000, Life Expect 5, Life Variance 0.5, Max Particles 300000, Target Feedback Loop POP `null1` |
| `noise1` | Noise POP | Seed 1, Period 2.5, Translate 4D `absTime.seconds * 0.1`, Combine Operation None, Gradient On, attribute `Grad1` |
| `noise2` | Noise POP | Same as `noise1`, but Seed 7 and attribute `Grad2` |
| `mathmix1` | Math Mix POP | Uniform `gain` (float) = 20. Block 1: cross, `Grad1.i012` and `Grad2.i012`, result `Curl`. Block 2: `Curl` multiplied by `gain`, result `PartVel` |
| `null1` | Null POP | End of the calculation |
| `geo1` | Geometry COMP | One In POP inside, material `pointsprite1` |
| `pointsprite1` | Point Sprite MAT | Point Size 1.5, color 0.55 / 0.8 / 1.0, Alpha 0.6, Blending on (Source Alpha, One) |
| `cam1` | Camera COMP | Translate Z 5 |
| `render1` | Render TOP | 1280 × 720, Background Alpha 1 |
| `out1` | Null TOP | Output |

## Things to try

- **Period** on both noises: 1 gives small, tangled swirls. 6 gives wide, slow currents.
- **gain** on the Math Mix POP: the speed of the flow. The paths stay the same.

## If something is wrong

- **Nothing moves**: the two noises need different seeds, the result must be named `PartVel` exactly, and the feedback loop must point to `null1`.
- **Everything flies off in one direction**: the second block of the Math Mix POP should multiply, not add.
- **The Math Mix POP shows an error**: add `.i012` to both scopes.
- **The points are pushed out of shape**: set Combine Operation to None on both noises.

Feel free to use this file in your own projects.
