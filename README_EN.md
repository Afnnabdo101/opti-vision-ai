# OPTICAL AI

![Optical AI animated banner](assets/banners/optical-ai-hero.svg)

An optical-practice decision-support platform for prescription review, lens and frame matching, engineering simulation, manufacturing risk prediction, and post-production quality inspection.

## Six intelligence modules
1. Prescription analysis and lens recommendation.
2. Face analysis, frame fit, and camera-based virtual try-on.
3. Lens engineering simulation for thickness, weight, and frame compatibility.
4. Pre-production manufacturing risk prediction.
5. Post-production lens quality inspection and visible-defect detection.
6. Explainable decision engine combining available module outputs.

See [six-model specifications](docs/six-ai-models.md) and the [implementation roadmap](docs/implementation-roadmap.md).

## Current repository status
This repository currently contains documentation, design concepts, and visual assets. It does not yet contain a working application, trained models, live camera inference, or validated optical calculations. Demonstration data must be clearly labelled.

## Target stack
- Frontend: React, Vite, JavaScript, Tailwind CSS.
- Backend: Python and FastAPI.
- Vision/ML: OpenCV, MediaPipe, and task-appropriate ML tools once suitable datasets exist.
- Later desktop packaging: Electron after the web app is functional.

## Safety and privacy
The camera requires explicit permission. Prefer local image processing and do not send face images or prescriptions to external services without consent. Outputs support an optical professional; they are not medical diagnoses.
