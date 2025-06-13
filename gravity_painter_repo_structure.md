# Gravity Painter - Proposed Repository Structure

This structure is designed for the MVP of "Gravity Painter," emphasizing clarity, organization, and the "Living Brand Lab" approach by documenting AI integration.

```
gravity-painter/
├── README.md
├── .gitignore
├── LICENCE
├── design/
│   ├── gravity_painter_mvp_design_doc.md
│   ├── gravity_painter_mvp_tasks.md
│   └── level_sketches/
│       └── simple_curve_layout.png
├── assets/
│   ├── visual/
│   │   ├── paint_particles/
│   │   │   └── blue_paint_particle.png
│   │   ├── emitters_basins/
│   │   │   ├── emitter_style_A.png
│   │   │   └── basin_style_A.png
│   │   ├── gravity_sources/
│   │   │   ├── attractor_icon.png
│   │   │   └── repulsor_icon.png
│   │   ├── environment/
│   │   │   └── canvas_texture.png
│   │   └── ui/
│   │       └── start_button.png
│   └── audio/
│       ├── sfx/
│       │   ├── paint_flow_loop.wav
│       │   └── basin_fill_chime.wav
│       └── music/
│           └── meditative_ambient_track.mp3
├── src/  (or source/)
│   ├── core/                           # Main game loop, scene management, input
│   │   └── game_manager.gd             # Example for Godot
│   ├── paint_system/                   # Paint particle logic, emitters
│   │   └── paint_particle.gd
│   │   └── paint_emitter.gd
│   ├── gravity_tools/                  # Attractor/Repulsor logic and placement
│   │   └── gravity_source.gd
│   ├── levels/                         # Level data, basin logic, puzzle definitions
│   │   └── level_01_simple_curve.tscn  # Example for Godot scene for a level
│   │   └── basin.gd
│   └── ui/                             # UI management and elements
│       └── ui_palette.gd
├── builds/ (or releases/)
│   └── gravity_painter_v0.1_web.zip
├── ai_experiments/
│   ├── physics_code/
│   │   └── particle_gravity_interaction_prompt.txt
│   │   └── generated_physics_snippet.py
│   ├── level_design_ideas/
│   │   └── llm_puzzle_suggestions.md
│   └── visual_style/
│       └── color_palette_moodboard_ai.png
│       └── paint_effect_shader_ideas.md
```

## Explanation of Main Directories:

*   **`README.md` (Root Level):**
    *   **Purpose:** The primary landing page for the repository. It will introduce "Gravity Painter," its serene puzzle concept, and its development as part of the "Living Brand Lab," highlighting the "design by me, code by AI" methodology.
    *   **Contents:** Game title, logline, brief description of gameplay, current MVP status, link to the `design/` folder (especially the MVP design doc), and notes on how AI is being used in the project's creation.

*   **`.gitignore` (Root Level):**
    *   **Purpose:** To specify files and directories that Git should ignore, keeping the repository clean from build artifacts, IDE configurations, and OS-specific files.
    *   **Contents:** Standard ignores for the chosen game engine (e.g., Godot's `.import` folder, Unity's `Library` folder), Python's `__pycache__`, compiled binaries if not stored in `builds/` via LFS.

*   **`LICENCE` (Root Level):**
    *   **Purpose:** Contains the full text of the open-source license (e.g., MIT, Apache 2.0) under which "Gravity Painter" is shared. This is crucial for defining how others can use, modify, and distribute the project.

*   **`design/`:**
    *   **Purpose:** Central location for all design documentation related to Gravity Painter.
    *   **Contents:**
        *   `gravity_painter_mvp_design_doc.md`: The core design document for the MVP.
        *   `gravity_painter_mvp_tasks.md`: The task breakdown for MVP development.
        *   `level_sketches/`: (Optional) For visual planning of puzzle layouts, like sketches for the "Simple Curve" puzzle, or ideas for future levels.

*   **`assets/`:**
    *   **Purpose:** Stores all art and audio assets required for the game.
    *   **Sub-folders:**
        *   `visual/`: Contains all graphical assets. This is further organized by type:
            *   `paint_particles/`: Sprites or textures for the different paint colors/effects.
            *   `emitters_basins/`: Visuals for the paint emitters and target basins.
            *   `gravity_sources/`: Sprites/icons for the attractor and repulsor tools.
            *   `environment/`: Backgrounds, canvas textures, obstacle visuals.
            *   `ui/`: Icons for buttons, palette elements, progress bar assets.
        *   `audio/`: Contains all sound files:
            *   `sfx/`: Sound effects for paint flow, gravity tool placement, basin interactions, UI clicks.
            *   `music/`: Background music tracks designed to be calm and meditative.

*   **`src/` (or `source/`):**
    *   **Purpose:** Contains all the source code for Gravity Painter. The internal structure should promote modularity and align with the conventions of the chosen game engine/framework.
    *   **Potential Sub-folders (example for Godot/similar structure):**
        *   `core/`: Fundamental game systems like the main game controller, scene management, input handling.
        *   `paint_system/`: Code related to paint particle behavior, physics, emission from emitters.
        *   `gravity_tools/`: Logic for placing gravity sources (attractors, repulsors), their effect on paint particles, and their UI representation.
        *   `levels/` (or `puzzles/`): Code or data files defining level layouts, basin properties, win conditions for each puzzle like "Simple Curve."
        *   `ui/`: Scripts for managing the user interface, such as the tool palette, buttons, and progress displays.

*   **`builds/` (or `releases/`):**
    *   **Purpose:** For storing compiled, playable versions of the game. This might be used for development snapshots or specific platform builds.
    *   **Contents:** Could be organized by version number and platform (e.g., `v0.1/gravity_painter_windows.zip`). GitHub Releases is also a good alternative for official releases.

*   **`ai_experiments/`:**
    *   **Purpose:** Key to the "Living Brand Lab" nature, this directory documents the integration and exploration of AI tools in the development of Gravity Painter.
    *   **Contents:**
        *   `physics_code/`: Prompts used to ask AI for physics code snippets (e.g., for particle interactions with gravity fields), the AI-generated code, and notes on how it was adapted.
        *   `level_design_ideas/`: Outputs from LLMs when prompted for puzzle layout concepts, or notes on AI-assisted brainstorming for level mechanics.
        *   `visual_style/`: AI-generated color palettes, mood board images that inspired visual elements, or explorations of shader effects for paint or gravity visuals.

This structure provides a robust framework for developing "Gravity Painter," facilitating both organized development and the transparent documentation of its "design by me, code by AI" process.
