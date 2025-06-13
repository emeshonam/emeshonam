# Black Hole: Code Weaver - MVP Task List

This task list is based on the MVP scope defined in the `code_weaver_mvp_design_doc.md`.

## 1. Design Tasks (Lead: You)

*   **DT01: Finalize MVP Puzzle Design:**
    *   Refine the logic and layout for 1-2 simple puzzles as per the design document (e.g., "Activate the Data Conduit"). Ensure solvability with the defined fragment types and gravity rules.
*   **DT02: Define Specific Fragment Placement for MVP Level:**
    *   Detail the starting positions of each Code Fragment and Anchor Point for the MVP level.
*   **DT03: Confirm Visual Cues for Fragment Interaction:**
    *   Solidify how fragment interactions (attraction, repulsion, seeking anchor) will be visually communicated to the player before full implementation (e.g., subtle glow, temporary connecting lines).
*   **DT04: Specify UI Text for MVP:**
    *   Write the exact text for the objective display for the MVP puzzle(s).
*   **DT05: Detail Success/Completion Feedback:**
    *   Define the exact sequence of visual and auditory cues for puzzle completion.

## 2. Visual Asset Creation Tasks (Lead: You, AI for Ideation/Placeholders)

*   **VA01: Create Code Fragment Sprites (3 Types):**
    *   Design and create distinct sprites for "Initializer" (Square, Cyan), "Connector" (Rectangle, Magenta), and "Terminator" (Circle, Yellow) fragments, including their internal animated glyphs. Use AI for initial shape/glyph ideation if helpful.
*   **VA02: Design Anchor Point Visuals:**
    *   Create visuals for "Anchor Alpha," "Anchor Beta," and "Anchor Gamma" points (as needed for MVP puzzles). Ensure they are visually distinct and suggest their purpose.
*   **VA03: Develop MVP Environment Assets:**
    *   Create the dark background, subtle grid, and placeholder "data stream" effects for the single MVP level. AI can generate texture ideas or patterns.
*   **VA04: Design Placeholder Black Hole Sprite:**
    *   Create a simple 2D swirling particle vortex for the Black Hole visual. AI concept art can serve as a base.
*   **VA05: Create Connection/Success Visual Effects:**
    *   Design sprites or simple animations for the "line of light" connection effect and the "energy surge" for puzzle completion.
*   **VA06: Design Repulsion Visual Effect:**
    *   Create a subtle shimmer or force-field like visual for when fragments repel each other.
*   **VA07: (Optional) Player Entity/Cursor Visual:**
    *   Design a simple visual for the player's cursor or avatar if not using a standard system cursor.

## 3. Audio Asset Creation Tasks (Lead: You, AI for Placeholders)

*   **AA01: Source/Generate Ambient Digital Hum:**
    *   Create or find (using AI sound generators for placeholders if needed) a low, humming digital soundscape.
*   **AA02: Source/Generate Fragment Interaction Sounds:**
    *   Create/find placeholder sounds for fragment pick-up, release, and their distinct "active hums" (3 types).
*   **AA03: Source/Generate Placeholder Black Hole Sounds:**
    *   Create/find a placeholder low-frequency thrum for the Black Hole. (Consumption sound can be deferred if not core to the first puzzle's mechanics).
*   **AA04: Source/Generate Success Chime/Swell:**
    *   Create/find a pleasing chime or synth swell for puzzle completion.
*   **AA05: (Optional) UI Click Sounds:**
    *   Create/find minimal UI click sounds if any interactive UI elements are present beyond text display.

## 4. Core Coding & Development Tasks (Lead: You with AI Code Assistance)

*   **CD01: Setup Basic Game Project & Scene:**
    *   Initialize the game project in the chosen engine/language (e.g., Godot, Pygame, Phaser). Create the main gameplay scene for the MVP level. (AI assist for boilerplate).
*   **CD02: Implement Player Interaction - Drag & Drop:**
    *   Code the ability for the player to select, drag, and release Code Fragments within the game area. (AI assist for input handling, object state changes).
*   **CD03: Implement Code Fragment Objects/Classes (3 Types):**
    *   Create classes or objects for each fragment type ("Initializer," "Connector," "Terminator") storing their properties (shape, color, type). (AI assist for class structure).
*   **CD04: Implement Core Gravity Mechanics:**
    *   Code the "gravity" rules:
        *   Attraction/repulsion between fragment types.
        *   Fragments seeking specific anchor points.
    *   Ensure this is based on proximity and fragment type. (AI assist for physics logic, vector math).
*   **CD05: Implement Anchor Point Objects/Classes:**
    *   Create objects for anchor points if they have specific interactive properties beyond being targets.
*   **CD06: Develop MVP Level Layout & Fragment Spawning:**
    *   Place fragments and anchor points in the MVP level as per DT02.
    *   Implement logic to initialize/spawn them correctly.
*   **CD07: Implement Puzzle Logic & Win Condition:**
    *   Code the logic to detect when the MVP puzzle's objective (e.g., correct sequence of fragments connected to an anchor) is met. (AI assist for state checking, event handling).
*   **CD08: Implement Visual Feedback for Interactions:**
    *   Connect fragment movements to gravity logic.
    *   Trigger connection/repulsion visual effects (VA05, VA06).
*   **CD09: Implement Audio Feedback for Interactions:**
    *   Trigger placeholder sounds for fragment actions and puzzle completion (AA01-AA04).
*   **CD10: Implement Basic UI Display:**
    *   Display the current objective text on screen.
*   **CD11: Implement Placeholder Black Hole Visual:**
    *   Add the Black Hole sprite to the scene (interaction logic beyond basic presence can be deferred if not in the first puzzle's core).
*   **CD12: Basic Game State Management (MVP):**
    *   Simple flow: Start level -> Player interacts -> Puzzle solved -> "Level Complete" message. (AI assist for state machine basics).
*   **CD13: Integrate Visual Assets:**
    *   Import and apply all created visual assets (VA01-VA07) to their respective game objects.
*   **CD14: Integrate Audio Assets:**
    *   Import and trigger all created audio assets (AA01-AA05).
*   **CD15: Testing & Debugging:**
    *   Thoroughly test the MVP puzzle, fragment interactions, and win conditions. Debug any issues.
---
This list should cover the essential tasks for building the MVP of "Black Hole: Code Weaver." Remember to break these down further into smaller sub-tasks as you begin development.
