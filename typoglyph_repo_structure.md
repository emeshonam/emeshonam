# TypoGlyph: The Animated Word Puzzle - Proposed Repository Structure

This structure is designed for the MVP of "TypoGlyph: The Animated Word Puzzle," focusing on clarity, organization, and documenting the "Living Brand Lab" aspect by tracking AI integration.

```
typoglyph-animated-word-puzzle/
├── README.md
├── .gitignore
├── LICENCE
├── design/
│   ├── typoglyph_mvp_design_doc.md
│   ├── typoglyph_mvp_tasks.md
│   └── letter_behavior_sketches/
│       └── letter_O_bounce_concept.png
├── assets/
│   ├── visual/
│   │   ├── typoglyphs/                 # Sprites/animations for each letter
│   │   │   ├── letter_A_spritesheet.png
│   │   │   └── letter_O_frames/
│   │   │       └── o_bounce_01.png
│   │   ├── environment/
│   │   │   └── artboard_background.png
│   │   └── ui/
│   │       ├── target_word_font.ttf
│   │       └── reset_button_icon.png
│   └── audio/
│       ├── sfx/
│       │   ├── letter_select.wav
│       │   ├── letter_bounce_O.wav
│       │   └── word_complete_fanfare.wav
│       └── music/                      # Optional for MVP, might be silent or minimal
│           └── ui_ambient_tones.mp3
├── src/  (or source/)
│   ├── core/                           # Main game logic, scene setup, physics world
│   │   └── game_controller.gd          # Example for Godot
│   ├── typoglyphs/                     # Code for individual TypoGlyph behaviors & properties
│   │   └── typoglyph_base.gd
│   │   └── letter_O_behavior.gd
│   ├── levels/                         # Level definitions, solution zone logic
│   │   └── level_mvp_01.gd             # Or a data file like level_01.json
│   │   └── solution_zone.gd
│   └── ui/                             # Scripts for UI elements like target word display
│       └── target_word_display.gd
├── builds/ (or releases/)
│   └── typoglyph_v0.1_web.zip
├── ai_experiments/
│   ├── animation_ideas/
│   │   └── letter_S_slither_prompt.txt
│   ├── physics_behaviors/
│   │   └── bouncy_O_rigidbody_setup.cs # Example if using Unity/C# with AI help
│   ├── word_lists/
│   │   └── easy_3_letter_words_ai.txt
│   └── puzzle_layouts/
│       └── llm_layout_suggestion_top.md
```

## Explanation of Main Directories:

*   **`README.md` (Root Level):**
    *   **Purpose:** The main introduction to the "TypoGlyph" repository. It will explain the game's concept of animated, physical letters, its current MVP development stage, and its role as a "Living Brand Lab" project, emphasizing the "design by me, code by AI" process.
    *   **Contents:** Project title, logline, gameplay overview, link to design documents, notes on AI tools used for aspects like physics brainstorming or word list generation.

*   **`.gitignore` (Root Level):**
    *   **Purpose:** Specifies intentionally untracked files for Git. This keeps the repository free of local IDE settings, build artifacts, and OS-specific temporary files.
    *   **Contents:** Standard ignores for the chosen game engine (e.g., Godot's `.import`, Unity's `Temp`/`Library`), Python's `*.pyc`, etc.

*   **`LICENCE` (Root Level):**
    *   **Purpose:** Contains the full open-source license text (e.g., MIT, CC-BY-SA for assets if different) that governs how the project and its assets can be used, shared, and modified.

*   **`design/`:**
    *   **Purpose:** Stores all design-related documentation for TypoGlyph.
    *   **Contents:**
        *   `typoglyph_mvp_design_doc.md`: The detailed MVP design specification.
        *   `typoglyph_mvp_tasks.md`: The development task list for the MVP.
        *   `letter_behavior_sketches/`: (Optional) Visual notes, diagrams, or sketches illustrating desired animations or physical behaviors for specific TypoGlyphs (e.g., how 'C' should roll or 'T' should act as a platform).

*   **`assets/`:**
    *   **Purpose:** Contains all visual and audio assets for the game.
    *   **Sub-folders:**
        *   `visual/`: All graphical elements.
            *   `typoglyphs/`: Sprites, sprite sheets, or animation frames for each individual letter (e.g., 'A', 'T', 'O', 'S').
            *   `environment/`: Backgrounds (e.g., the artboard texture), platform visuals, Solution Zone graphics.
            *   `ui/`: Assets for UI elements like custom fonts for the target word, button icons.
        *   `audio/`: All sound files.
            *   `sfx/`: Sound effects for TypoGlyph interactions (selection, movement, collision, property-specific sounds like 'O' bouncing), UI feedback, and success notifications.
            *   `music/`: (Optional for MVP) Subtle ambient music or tones if desired.

*   **`src/` (or `source/`):**
    *   **Purpose:** Houses the game's source code. The structure should be logical and follow conventions of the chosen development environment.
    *   **Potential Sub-folders (example for a component-based engine):**
        *   `core/`: Core game systems, main loop, scene management, physics world setup.
        *   `typoglyphs/`: Scripts defining the behavior, physics properties, and animations for each type of TypoGlyph. Might include a base class and derived classes for each letter.
        *   `levels/` (or `puzzles/`): Code or data files for level layouts, defining the target word, available letters, initial positions, and specific logic for the Solution Zone.
        *   `ui/`: Scripts for managing UI elements, displaying the target word, handling button presses.

*   **`builds/` (or `releases/`):**
    *   **Purpose:** For storing compiled, playable versions of "TypoGlyph." Useful for sharing development progress or specific platform builds.
    *   **Contents:** Organized by version and platform (e.g., `v0.1/typoglyph_windows.exe`). GitHub Releases can also be used for more formal releases.

*   **`ai_experiments/`:**
    *   **Purpose:** Essential for the "Living Brand Lab" aspect, this directory is for documenting AI tool usage in the TypoGlyph project.
    *   **Contents:**
        *   `animation_ideas/`: Prompts given to LLMs for animation logic, or notes from AI concepting tools for letter movements.
        *   `physics_behaviors/`: AI-generated code snippets for physics interactions (e.g., setting up a bouncy material for 'O', making 'A' heavy), and notes on their integration.
        *   `word_lists/`: Text files of words generated by AI for use in puzzles.
        *   `puzzle_layouts/`: Suggestions from LLMs for simple puzzle arrangements based on letter properties.

This repository structure should serve the "TypoGlyph" MVP well, providing clear organization for development and for showcasing the experimental "design by me, code by AI" process.
