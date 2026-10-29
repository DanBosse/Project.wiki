 
# TorusOS: Sovereign Convergence Operating System

## Overview

**TorusOS** is an advanced, high-performance, higher-half x86_64 operating system built around a modular 6-Tier Sovereign Convergence Stack. Featuring a custom kernel architecture, Limine boot integration, real-time hardware acceleration, physics-based motion engines, wide-gamut cinematic color pipelines, and dedicated studio productivity applications, TorusOS unifies high-performance computing with an immersive spatial user experience.

---

## Core Architecture & Subsystems

* **Higher-Half Kernel & Boot**: Executes in higher-half canonical space (`x86_64`), managed by robust bootstrapping routines, custom GDT/IDT initialization, PIC/IRQ hardware remapping, and Ring 0 SIMD (AVX/SSE) vector unit configuration.
* **PhaseCore Execution Engine**: Provides a deterministic lower-level instruction and opcode dispatch framework.
* **AuraScript Compiler**: Features an Omni-Edition front-end multi-paradigm parser and cascade layer engine that interprets and executes system-level scripts.
* **Memory & Storage Subsystems**:
* **SOT-MRAM**: Spin-Orbit Torque MRAM simulation supporting zero-latency write/read operations ($t_{REFI} = 0$).
* **TwinPrimeAlloc**: Layer 0 memory allocator leveraging twin prime math pools and deterministic spacing ($\Delta = 2$).


* **Spatial Compositor & StudioLens**: Delivers a Tier 6 spatial multi-line and cursor compositor environment supporting grid, stacked, and spawned layouts.

---

## Integrated Studio & Productivity Suites

TorusOS features deeply embedded, native applications designed for development, creative engineering, and documentation:

* **Sovereign Office (`office`, `officecomms`, `officetelemetry`)**: A native document productivity suite featuring a custom high-performance `font8x8_basic` bitmap font rendering engine, windowed workspace frames, live telemetry bridging, and secure office communications.
* **Aura AI (`aura`)**: Ring 0 Sovereign Intelligence Core and neural reasoning engine connected directly to the StudioLens spatial backplane and FlowScript IR.
* **AuraCad (`auracad`)**: Parametric CAD and physics-inspired engineering workspace featuring vector solid bodies, constraint nodes, and spatial axes rendering.
* **PhysicsLab (`physicslab`)**: Physics simulation workspace driven by mass, stiffness, and damping spring motion equations (`AuraSpring`).
* **StudioLens Multimedia Suites**:
* **Video Studio (`videostudio`)**: Non-linear editor (NLE) supporting track-based video and audio clip management.
* **Audio Studio (`audiostudio`)**: Digital Audio Workstation (DAW) and mixer featuring multi-channel fader slots and real-time audio routing.
* **Graphics Studio (`graphicsstudio`)**: Design canvas featuring vector and gradient layers.



---

## Technical Highlights & Tooling

* **Build Pipeline**: Modular compilation pipeline utilizing strict freestanding flags (`-ffreestanding`, `-nostdlib`, `-mno-red-zone`, `-mcmodel=kernel`) paired with automated Limine ISO generation and QEMU hardware emulation.
* **State Continuity**: Integrated optical backplane and state continuity protocols (`AuraLink`) ensuring rapid cross-subsystem telemetry and synchronization.

Five windows open and highlighted. Ready for the final Phase and make it all come together in the DeskTop
 
![alt]<img width="538" height="442" alt="image" src="https://github.com/user-attachments/assets/0cb9f054-7403-4773-93e2-b48f3874e981" />


 