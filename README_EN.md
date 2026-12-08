<div align="center">

<img src="assets/logo/opti-vision-animated.gif" width="112" alt="OPTI VISION AI mark">

# OPTI VISION AI

### Intelligent optical measurement, prescription analysis, lens selection, and virtual try-on

[English](README_EN.md) · [العربية](README.md)

<img src="assets/banners/opti-vision-hero.png" alt="OPTI VISION AI visual concept" width="100%">

</div>

> A medical-technology graduation project concept that connects optical measurements and prescription data to clearer eyewear decisions.

## Product direction

OPTI VISION AI is designed as a guided workflow: measure PD and segment height, review SPH/CYL/AXIS/ADD values, compare lens-index options, explore frame suggestions, and preview a virtual try-on.

The visuals in this repository are **interface concepts**. Camera inference, clinical validation, real prescription interpretation, and live virtual try-on are not implemented yet.

## What the concept covers

| Area | Direction |
| --- | --- |
| Optical measurements | PD and segment-height guidance |
| Prescription analysis | SPH, CYL, AXIS, and ADD normalization |
| Lens recommendation | Index, coating, and use-case comparison |
| Frame suggestions | Face-shape and frame-geometry matching |
| Virtual try-on | Landmark-aligned eyewear preview concept |
| Client report | A readable summary of inputs and recommendations |

![Optical measurement concept](assets/illustrations/optical-measurements.png)

## Interface concept

![Dashboard concept](assets/screenshots/dashboard-concept.png)

The palette uses deep navy `#071A2B`, clinical cyan `#58E6F2`, optical violet `#8F7CFF`, mint `#B8F28B`, and amber `#FFB86B`. Motion is reserved for focus, measurement progress, and state changes so that the interface remains calm and readable.

## System flow

```mermaid
flowchart LR
  A[Camera / user input] --> B[Vision preprocessing]
  B --> C[Face landmarks]
  B --> D[Optical measurement]
  E[Prescription fields] --> F[Prescription analysis]
  D --> G[Measurement profile]
  F --> H[Lens recommendation]
  G --> H
  C --> I[Frame shape matching]
  H --> J[Virtual try-on concept]
  I --> J
  J --> K[Client report]
```

Editable source: [`assets/diagrams/system-architecture.mmd`](assets/diagrams/system-architecture.mmd).

## Optical measurement

PD represents the distance between pupils. Segment height represents the vertical fitting reference from the frame datum to the pupil center. Both values depend on the fitting method and selected frame.

## Prescription fields

The planned form supports sphere (SPH), cylinder (CYL), axis, and addition (ADD), separated by right and left eye. The review step should show normalized values before any recommendation is displayed.

## Lens recommendation

A future recommendation service can compare refractive index, thickness, coatings, frame dimensions, and intended use. It should explain the factors behind each suggestion instead of returning an opaque score.

## Face analysis and virtual try-on

![Virtual try-on concept](assets/illustrations/virtual-try-on.png)

The concept uses face landmarks to estimate frame placement and proportion. It is a visual direction only; it does not claim a live overlay or clinical accuracy.

## Motion studies

![Optical scan animation](assets/animations/optical-scan.gif)

![Workflow animation](assets/animations/workflow-pulse.gif)

These GIFs are lightweight README-safe motion studies. They illustrate measurement focus and workflow progression without using JavaScript or CSS in GitHub Markdown.

## User journey

```mermaid
flowchart LR
    A([Start]) --> B[Capture face]
    B --> C[Measure PD and segment height]
    C --> D[Enter prescription]
    D --> E[Analyze SPH / CYL / AXIS / ADD]
    E --> F[Compare lenses]
    F --> G[Suggest frames]
    G --> H[Virtual try-on]
    H --> I([Client report])
```

## Technology and implementation

- **Machine learning and computer vision:** Python.
- **Application implementation:** Flutter.
- This milestone contains documentation and visual concepts; executable Python and Flutter modules are planned next.

## Repository map

```text
assets/       brand mark, visuals, animations, and editable diagrams
docs/         product and technical direction
src/          reserved modules for the executable implementation
tests/        reserved validation space
README.md     Arabic default presentation
README_EN.md  English presentation
README_AR.md  Arabic compatibility copy
```

No empty feature files are presented as completed code. The source folders will receive implementation modules as they are built.

## Local setup

```bash
git clone https://github.com/Afnnabdo101/opti-vision-ai.git
cd opti-vision-ai
```

This first milestone is a documentation and interface-concept repository.

## Team and contact

Project owner: [Afnan Labobo](https://github.com/Afnnabdo101)

Contributions should describe the affected optical workflow and include a verification note for any clinical or measurement-related change.

## License

Released under the [MIT License](LICENSE).
