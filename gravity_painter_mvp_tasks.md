# Gravity Painter - MVP Task List

This task list is based on the MVP scope defined in the `gravity_painter_mvp_design_doc.md`.

## 1. Design Tasks (Lead: You)

*   **DT01: Finalize MVP Puzzle Design ("Simple Curve"):**
    *   Confirm exact positions for emitter(s), basin(s), and any obstacles for the "Simple Curve" puzzle.
    *   Specify the number of available Attractors/Repulsors and their default strengths/radii if not player-adjustable in MVP.
    *   Define the required paint particle count for basin completion.
*   **DT02: Specify Paint Properties for MVP:**
    *   Finalize the exact color (e.g., HEX code for vibrant blue), flow rate (particles/sec), and initial emission angle for the Paint Emitter.
*   **DT03: Define Visual Feedback Details:**
    *   Sketch or describe the visual indication for gravity source radius of effect.
    *   Detail how a basin visually fills and indicates it's full (e.g., color change, checkmark appearance).
*   **DT04: Outline UI Layout and Elements:**
    *   Sketch the basic layout for the UI: palette for gravity sources, start/reset buttons, and any basin progress indicators.
*   **DT05: Confirm Success/Completion Sequence:**
    *   Detail the sequence of events (visual and auditory) upon successful level completion.

## 2. Visual Asset Creation Tasks (Lead: You, AI for Ideation/Placeholders)

*   **VA01: Create Paint Emitter Sprite(s):**
    *   Design and create the visual for the Paint Emitter outlet (e.g., simple circle/nozzle).
*   **VA02: Create Target Basin Sprite(s):**
    *   Design and create the visual for the Target Basin, including its empty and progressively filled states (or elements for dynamic filling).
*   **VA03: Create Gravity Source Sprites (Attractor & Repulsor):**
    *   Design distinct sprites for the Attractor (e.g., orange circle) and Repulsor (e.g., purple square), including any internal animation/icon. Use AI for initial shape/icon ideation.
*   **VA04: Create Paint Particle Sprite/Effect:**
    *   Design the visual for individual paint particles (e.g., small colored circles with slight glow/trail).
*   **VA05: Design MVP Environment Assets:**
    *   Create the minimalist background (color, optional paper/canvas texture).
    *   Create visuals for level boundaries and the simple static obstacle for "Simple Curve" puzzle. AI can generate texture ideas.
*   **VA06: Design UI Elements:**
    *   Create icons for the Attractor/Repulsor in the selection palette.
    *   Design "Start Flow" and "Reset Level" buttons.
    *   Design visuals for basin progress bars (if used).
*   **VA07: (Optional) Create Radius of Effect Visual:**
    *   Design a translucent circle or similar visual to indicate the gravity sources' radius of effect during placement/activity.

## 3. Audio Asset Creation Tasks (Lead: You, AI for Placeholders)

*   **AA01: Source/Generate Ambient Background Sound:**
    *   Create or find (using AI sound generators for placeholders) calm, meditative music or subtle ambient textures.
*   **AA02: Source/Generate Paint Flow Sounds:**
    *   Create/find a soft, continuous liquid sound for paint flow.
*   **AA03: Source/Generate Gravity Source Sounds:**
    *   Create/find distinct sounds for:
        *   Gravity source placement.
        *   Gentle active hum for Attractors/Repulsors.
*   **AA04: Source/Generate Target Basin & Success Sounds:**
    *   Create/find sounds for:
        *   Paint particles entering a basin ("bloop").
        *   Basin full chime/swell.
        *   Level complete flourish.
*   **AA05: (Optional) UI Click Sounds:**
    *   Create/find minimal, soft UI click sounds for button interactions.

## 4. Core Coding & Development Tasks (Lead: You with AI Code Assistance)

*   **CD01: Setup Basic Game Project & Scene:**
    *   Initialize project in chosen engine (e.g., Godot, Pygame, Phaser). Create the main gameplay scene for the MVP level. (AI assist for boilerplate).
*   **CD02: Implement Paint Emitter Logic:**
    *   Code the emitter to spawn Paint Particles at the defined flow rate, color, and emission angle. (AI assist for particle generation).
*   **CD03: Implement Paint Particle Class & Basic Physics:**
    *   Create a class for Paint Particles with properties (position, velocity).
    *   Implement basic movement and application of forces.
    *   Code simple collision with level boundaries. (AI assist for physics, vector math).
*   **CD04: Implement Gravity Source Placement & Properties:**
    *   Allow player to select and place Attractors/Repulsors from UI onto the canvas (limited quantity).
    *   Store their position, strength, and radius of effect. (AI assist for UI interaction, object instantiation).
*   **CD05: Implement Gravity Force Application:**
    *   Code the logic for Attractors and Repulsors to exert force on paint particles within their radius. (AI assist for physics calculations).
*   **CD06: Implement Target Basin Logic:**
    *   Code basins to detect and count entering paint particles of the correct color.
    *   Update visual fill state of the basin.
*   **CD07: Implement MVP Level Setup ("Simple Curve"):**
    *   Place emitter(s), basin(s), and obstacle(s) for the "Simple Curve" puzzle as per DT01.
*   **CD08: Implement Win Condition Logic:**
    *   Check if all target basins are filled to capacity. Trigger level completion state. (AI assist for state management).
*   **CD09: Develop Basic UI Functionality:**
    *   Implement the gravity source selection palette.
    *   Implement "Start Flow" and "Reset Level" button functionality.
    *   Display basin fill progress (if applicable).
    *   Display "Level Complete" message.
*   **CD10: Integrate Visual Assets:**
    *   Import and apply all created visual assets (VA01-VA07) to their respective game objects and UI elements.
*   **CD11: Integrate Audio Assets (Placeholders):**
    *   Import and trigger placeholder audio assets (AA01-AA05) for core game events.
*   **CD12: Testing & Debugging:**
    *   Thoroughly test the "Simple Curve" puzzle, paint physics, gravity interactions, and win conditions. Debug any issues.

---
This list should provide a clear set of tasks for building the Gravity Painter MVP.
