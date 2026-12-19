# TorusSM: State Machine

> **[A Better Society](https://github.com/DanBosse/Project/wiki/A-Better-Society)** — an example of what the AI can do, and where its author wants to take it: the AI and workflow framework (map everything out · keep track of everything · evaluate · debate) that runs on the TorusSM / AuraAI state machine described in this wiki.

> **Naming note:** ~~Sovereign~~ is being deleted from the system, as it has been from the wiki information. Remaining occurrences in the code are legacy naming awaiting removal. "Sovereignty" is a separate word and stays.

## Overview

**TorusSM** is an advanced, high-performance, higher-half x86_64 state machine built around a modular 6-Tier Convergence Stack. Featuring a custom kernel architecture, Limine boot integration, real-time hardware acceleration, physics-based motion engines, wide-gamut cinematic color pipelines, and dedicated studio productivity applications, TorusSM unifies high-performance computing with an immersive spatial user experience.

---

## Core Architecture & Subsystems

* **Higher-Half Kernel & Boot**: Executes in higher-half canonical space (`x86_64`), managed by robust GDT/IDT structures and a custom VGA text-mode console.
* **PhaseCore Execution Engine**: Provides a deterministic lower-level instruction and opcode dispatch runtime built to enforce boundaries.
* **AuraScript Compiler**: Features an Omni-Edition front-end multi-paradigm parser and cascade layer designed for secure execution profiling.
* **Memory & Storage Subsystems**:
* **SOT-MRAM**: Spin-Orbit Torque MRAM simulation supporting zero-latency write/read operations ($t_{write} \approx 0.1ns$, $t_{read} \approx 0.1ns$).
* **TwinPrimeAlloc**: Layer 0 memory allocator leveraging twin prime math pools and deterministic spatial allocation boundaries.


* **Spatial Compositor & StudioLens**: Delivers a Tier 6 spatial multi-line and cursor compositor engine backed by GPU-accelerated canvas layers.

---

## Integrated Studio & Productivity Suites

TorusSM features deeply embedded, native applications designed for development, creative engineering, and media production:

* **Office (`office`, `officecomms`, `officetelemetry`)**: A native document productivity suite providing word processing, spreadsheets, and presentations with absolute data sovereignty.
* **Aura AI (`aura`)**: Ring 0 Intelligence Core and neural reasoning engine connected directly to the hardware backplane.
* **AuraCad (`auracad`)**: Parametric CAD and physics-inspired engineering workspace featuring vector geometry, spatial constraints, and simulation telemetry.
* **PhysicsLab (`physicslab`)**: Physics simulation workspace driven by mass, stiffness, and damping constants to model physical properties and kinematics.
* **StudioLens Multimedia Suites**:
* **Video Studio (`videostudio`)**: Non-linear editor (NLE) supporting track-based video and audio compositing.
* **Audio Studio (`audiostudio`)**: Digital Audio Workstation (DAW) and mixer featuring multi-channel mixing, MIDI sequencing, and real-time effects processing.
* **Graphics Studio (`graphicsstudio`)**: Design canvas featuring vector and gradient layers.



---

## Technical Highlights & Tooling

* **Build Pipeline**: Modular compilation pipeline utilizing strict freestanding flags (`-ffreestanding`, `-fno-stack-protector`, `-mno-red-zone`) compiled with GCC/Clang and assembled via NASM.
* **State Continuity**: Integrated optical backplane and state continuity protocols (`AuraLink`) ensure absolute security and persistence across hardware states.

Five windows open and highlighted. Ready for the final Phase and make it all come together in the DeskTop
 
![alt]<img width="538" height="442" alt="image" src="https://github.com/user-attachments/assets/0cb9f6ea-5be4-4e6e-bf2f-4a7efbfc5efc" />