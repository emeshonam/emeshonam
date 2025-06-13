# TypoGlyph: The Animated Word Puzzle - MVP Task List

This task list is based on the MVP scope defined in the `typoglyph_mvp_design_doc.md`.

## 1. Design Tasks (Lead: You)

*   **DT01: Finalize MVP TypoGlyph Set & Properties:**
    *   Confirm the 3-4 specific letters for the MVP (e.g., A, T, O, P/S).
    *   Detail their exact visual characteristics (font inspiration, color HEX codes) and refine descriptions of their unique physical properties/animations.
*   **DT02: Design MVP Puzzle ("TOP" or alternative):**
    *   Finalize the target word for the MVP level.
    *   Sketch the exact layout of the level, including the Solution Zone, starting positions of TypoGlyphs (target and distractors), and any simple platforms or obstacles.
    *   Ensure the puzzle is solvable with the defined glyph properties.
*   **DT03: Define Solution Zone Mechanics:**
    *   Specify the exact dimensions and visual appearance of the Solution Zone.
    *   Detail the logic for how it detects correctly ordered and stable letters.
*   **DT04: Specify Player Interaction Details:**
    *   Confirm if any secondary interactions (nudge, rotate) will be in MVP or deferred. If in, define how they are triggered.
*   **DT05: Outline Visual Feedback for Interactions:**
    *   Describe how glyph selection, property activation (e.g., 'O' bouncing), and successful letter placement in the Solution Zone will be visually communicated.

## 2. Visual Asset Creation Tasks (Lead: You, AI for Ideation/Placeholders)

*   **VA01: Create TypoGlyph Sprites (3-4 Letters):**
    *   Design and create sprite sheets or individual sprites for each chosen MVP TypoGlyph (e.g., 'A', 'T', 'O', 'P' or 'S'). This includes their static state and any simple animation frames (e.g., 'O' squashing, 'S' slithering). Use AI for initial font style/shape ideation.
*   **VA02: Design Solution Zone Visuals:**
    *   Create the visual asset(s) for the Solution Zone, including any placeholder guides (e.g., `_ _ _`).
*   **VA03: Develop MVP Environment Assets:**
    *   Create the clean, minimalist background (color, optional texture).
    *   Design any simple platforms or boundaries for the MVP level.
*   **VA04: Design UI Elements:**
    *   Create visuals for the Target Word display.
    *   Design "Reset Level" button icon/sprite.
    *   (If applicable) Visuals for a "holding pen" for letters.
*   **VA05: Create Visual Feedback Effects:**
    *   Design simple effects for: successful letter placement in zone, word completion fanfare (e.g., glow, particle burst).

## 3. Audio Asset Creation Tasks (Lead: You, AI for Placeholders)

*   **AA01: Source/Generate Ambient Background Sound:**
    *   Create or find (using AI sound generators for placeholders) quiet, focused ambient sounds (e.g., soft studio sounds, subtle tones).
*   **AA02: Source/Generate TypoGlyph Interaction Sounds:**
    *   Create/find placeholder sounds for:
        *   Glyph selection/pickup & drop.
        *   Generic collision "knock."
        *   Specific property sounds (e.g., 'O' bounce "boing," 'S' "swish").
*   **AA03: Source/Generate Solution Zone & Success Sounds:**
    *   Create/find sounds for:
        *   Correct letter placement in Solution Zone (gentle chime/click).
        *   Word completion fanfare.
*   **AA04: (Optional) UI Click Sounds:**
    *   Create/find minimal, soft UI click sounds for button interactions.

## 4. Core Coding & Development Tasks (Lead: You with AI Code Assistance)

*   **CD01: Setup Basic Game Project & Scene:**
    *   Initialize project in chosen engine (e.g., Godot, Unity, Phaser). Create the main gameplay scene for the MVP level. (AI assist for boilerplate).
*   **CD02: Implement TypoGlyph Objects/Classes (3-4 Types):**
    *   Create classes for each MVP TypoGlyph, including their visual representation, unique physical properties (mass, friction, bounciness), and simple animation states. (AI assist for class structure, physics property setup).
*   **CD03: Implement Basic 2D Physics:**
    *   Set up the physics environment (gravity).
    *   Ensure TypoGlyphs have rigid bodies and collide with each other and level boundaries. (AI assist for physics engine setup).
*   **CD04: Implement Player Interaction (Drag & Drop):**
    *   Code the ability for the player to select, drag, and release TypoGlyphs. (AI assist for input handling, object manipulation).
*   **CD05: Implement TypoGlyph Unique Behaviors/Animations:**
    *   Code the specific behaviors (e.g., 'O' rolling, 'A' stability, 'S' sliding) and link them to their simple animations. (AI assist for animation state logic, applying forces for behavior).
*   **CD06: Implement Solution Zone Logic:**
    *   Code the Solution Zone to detect which letters are inside it, their order, and if they are stable.
    *   Implement logic to check against the Target Word. (AI assist for collision detection, array/list manipulation, string comparison).
*   **CD07: Develop MVP Level Setup:**
    *   Place TypoGlyphs (target and distractors) and the Solution Zone in the MVP level as per DT02.
    *   Define the Target Word for the level.
*   **CD08: Implement Win Condition Logic:**
    *   Trigger level completion state when the Solution Zone detects the correct word.
*   **CD09: Develop Basic UI Functionality:**
    *   Display the Target Word.
    *   Implement the "Reset Level" button functionality.
    *   Display "Level Complete" message.
*   **CD10: Integrate Visual Assets:**
    *   Import and apply all created visual assets (VA01-VA05) to their respective game objects and UI elements.
*   **CD11: Integrate Audio Assets (Placeholders):**
    *   Import and trigger placeholder audio assets (AA01-AA04) for core game events.
*   **CD12: Testing & Debugging:**
    *   Thoroughly test the MVP puzzle, TypoGlyph interactions, physics, and win conditions. Debug any issues.

---
This list outlines the key tasks for creating the "TypoGlyph: The Animated Word Puzzle" MVP.
