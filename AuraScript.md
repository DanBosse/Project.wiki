> aurascript_dump

  AURASCRIPT ULTIMATE SPECIFICATION & RING 3 CONTAINERS (v8)

[1. CORE PARADIGM & ARCHITECTURE]
  - Multi-paradigm execution engine combining declarative UI cascades,
    symbolic tensor math, and real-time spring physics dynamics.
  - Ring 0 zero-copy memory mapping via Twin-Prime allocation blocks.

[2. FORMAL GRAMMAR, TOKENS & AST]
  - Grammar: Mathematical description of valid AuraScript programs.
  - Backus-Naur Form (BNF): Formal syntax notation defining valid nodes.
  - Token: Smallest meaningful unit (identifiers, keywords, OKLCH, tensors).
  - Abstract Syntax Tree (AST): Pratt-parsed hierarchical code structure.

[3. DATA, VARIABLES & CONSTANTS]
  - Data Types: int64, float64, string, OKLCH Color Vectors, Spring Tensors.
  - Variables (var): Named mutable storage locations managed via state.
  - Constants (const): Unchanging values baked into node layouts.

[4. CLASSES, OBJECTS & CASCADE LAYERS]
  - Classes: Reusable declarative node blueprints and templates.
  - Objects: Instantiated runtime component nodes in spatial graph.
  - Cascades: Downward inheritance of color spaces and layout constraints.

[5. FUNCTIONS, MODULES, LIBRARIES & FRAMEWORKS]
  - Functions/Methods: Reusable blocks (e.g., manifold.evaluate).
  - Modules: Collections of related spatial layout code and widgets.
  - Libraries: Reusable code packages linked at compile time.
  - Frameworks: TorusOS structures (Spatial Shell, Compositor, NPU).

[6. SYMBOLIC MATH & SPRING PHYSICS]
  - Symbolic Math: Geometric evaluation over integer/floating manifolds.
  - Spring Physics: Verlet integration for spring(mass, stiffness, damping).

[7. RING 3 ISOLATION CONTAINERS & USER-SPACE SHELLS]
  - Ring 3 Sandbox: Secure user-space container isolated via page tables.
  - User Shell: Restricted IPC command line interface running in Ring 3.
  - Container Bridge: Twin-Prime zero-copy shared memory channels to Ring 0.

[8. TORUSOS COMMAND REGISTRY & KERNEL BINDINGS]
  - aurascript: Compile default kernel.as source file.
  - aurascript_dump: Stream full language specification from Ring 0.
  - sandbox / container: Spawn and manage Ring 3 user-space shells.

[9. CODE EXAMPLES & SYNTAX USAGE]
  // Hello World
  node HelloWorld {
      text: "Hello, TorusOS Ring 0!";
      oklch_base: [0.90, 0.05, 100.0];
  }

  // Ring 3 Container & User Shell Example
  container Ring3ShellInstance {
      privilege: ring3_sandbox;
      memory_limit_mb: 64;

      node UserTerminal {
          layout: vertical_stack;
          prompt: "user@torus-sandbox:/# ";
          allow_ipc: true;
      }
  }
=================================================================
Status: Ultimate v8 specification with Ring 3 containers active.
=================================================================
>