# Black Hole: Code Weaver - Proposed Repository Structure

This structure is designed for the MVP of "Black Hole: Code Weaver," keeping in mind clarity, organization, and the "Living Brand Lab" aspect of the project.

```
black-hole-code-weaver/
├── README.md
├── .gitignore
├── design/
│   ├── code_weaver_mvp_design_doc.md
│   ├── code_weaver_mvp_tasks.md
│   └── sketches_and_wireframes/      # Optional: For early visual ideas
│       └── example_sketch.png
├── assets/
│   ├── visual/
│   │   ├── fragments/
│   │   │   ├── initializer_fragment.png
│   │   │   └── ... (other fragment sprites)
│   │   ├── environment/
│   │   │   ├── background_grid.png
│   │   │   └── ...
│   │   ├── ui/
│   │   │   └── ... (any UI elements like buttons, icons if needed)
│   │   └── effects/
│   │       └── connection_effect.png
│   └── audio/
│       ├── sfx/
│       │   ├── fragment_pickup.wav
│       │   └── ... (sound effects)
│       └── music/
│           └── ambient_theme_placeholder.mp3
├── src/  (or source/)
│   ├── core/                           # Core game logic, main loop, scene management
│   │   └── main_game.gd                # Example for Godot Engine
│   │   └── player_interaction.py       # Example for Pygame
│   ├── fragments/                      # Code related to fragment types and behavior
│   │   └── fragment_base_class.gd
│   │   └── initializer_fragment_logic.gd
│   ├── puzzles/                        # Puzzle definitions, level data, win conditions
│   │   └── mvp_puzzle_01.json          # Or code file for puzzle logic
│   ├── ui/                             # UI management code
│   │   └── objective_display.gd
│   └── utils/                          # Utility functions, helpers
│       └── vector_math_helpers.gd
├── builds/ (or releases/)
│   └── web_build_v0.1.zip              # Example for a web build
│   └── windows_build_v0.1.exe
├── ai_experiments/
│   ├── visual_ideation/
│   │   ├── fragment_concepts_midjourney.md # Prompts and links/images
│   │   └── environment_moodboard_dalle.png
│   ├── code_assistance/
│   │   ├── copilot_fragment_physics_notes.md
│   │   └── chatgpt_puzzle_logic_stubs.txt
│   └── audio_placeholders/
│       └── ai_sfx_generation_notes.md
└── LICENCE                             # e.g. MIT, GPL
```

## Explanation of Main Directories:

*   **`README.md` (Root Level):**
    *   **Purpose:** The main entry point for the repository. It should provide an overview of "Black Hole: Code Weaver," explain its concept, and explicitly state its nature as a "Living Brand Lab" project.
    *   **Contents:** Project title, logline, brief description, current status (MVP development), instructions on how to play (once builds are available), and links to key documents in the `/design` folder. It should also discuss the "design by me, code by AI" philosophy being explored.

*   **`.gitignore` (Root Level):**
    *   **Purpose:** Specifies intentionally untracked files that Git should ignore.
    *   **Contents:** Standard ignore patterns for the chosen game engine/language (e.g., Godot's `.import/` files, Python's `__pycache__/`, `*.pyc`), OS-specific files (e.g., `.DS_Store`), and build artifacts from the `/builds` directory if they are not meant to be tracked directly in Git (often, only release tags point to build artifacts).

*   **`design/`:**
    *   **Purpose:** To store all design-related documentation for the project. This keeps design thinking organized and accessible.
    *   **Contents:**
        *   `code_weaver_mvp_design_doc.md`: The detailed MVP design document.
        *   `code_weaver_mvp_tasks.md`: The task list for MVP development.
        *   `sketches_and_wireframes/`: (Optional) For early visual concepts, UI flow diagrams, or level sketches.

*   **`assets/`:**
    *   **Purpose:** Contains all visual and audio assets used in the game.
    *   **Sub-folders:**
        *   `visual/`: For all graphics, sprites, textures, UI elements. Further sub-foldering (e.g., `fragments/`, `environment/`, `ui/`, `effects/`) is recommended for organization.
        *   `audio/`: For all sound effects (`sfx/`) and music tracks (`music/`).

*   **`src/` (or `source/`):**
    *   **Purpose:** Houses all the game's source code. The internal structure can vary based on the chosen game engine or programming language but should aim for modularity.
    *   **Potential Sub-folders:**
        *   `core/`: Core game systems like the main game loop, scene management, input handling.
        *   `fragments/`: Code defining the Code Fragments, their types, properties, and specific behaviors/gravity rules.
        *   `puzzles/` or `levels/`: Definitions for puzzle logic, level data, specific win conditions, and potentially level editor tools if developed.
        *   `ui/`: Code related to managing and updating the user interface.
        *   `utils/`: Helper functions, common utilities, or mathematical libraries used across the project.
    *   *(Note: For Godot, this might be the root of the Godot project where `project.godot` resides, and scripts are co-located with scenes/nodes in a more Godot-idiomatic way, but still logically separated).*

*   **`builds/` (or `releases/`):**
    *   **Purpose:** To store compiled, playable versions of the game, especially for different platforms.
    *   **Contents:** Sub-folders for different versions or platforms (e.g., `v0.1/`, `web/`, `windows/`).
    *   *(Note: GitHub Releases is often a better way to manage actual releases, linking to tagged commits. This folder might be used for development builds or if direct binary storage in the repo is preferred for some reason, but be mindful of file size limits.)*

*   **`ai_experiments/`:**
    *   **Purpose:** Crucial for the "Living Brand Lab" aspect. This directory is dedicated to documenting the use of AI tools throughout the development process. It makes the AI integration transparent and shareable.
    *   **Contents:**
        *   `visual_ideation/`: Prompts used for image generation tools (Midjourney, DALL-E), selected AI-generated images that inspired final assets, notes on the process.
        *   `code_assistance/`: Examples of prompts given to AI code assistants, generated code snippets (clearly marked as AI-generated and noting if/how they were modified), and reflections on the utility of these tools.
        *   `audio_placeholders/`: Notes on AI tools used for sound generation, prompts, and the generated placeholder audio files or links to them.

*   **`LICENCE` (Root Level):**
    *   **Purpose:** Contains the full text of the open-source license under which the project is shared (e.g., MIT, Apache 2.0, GPL). Essential for any public GitHub repository.

This structure provides a good balance between standard game development practices and the unique requirements of showcasing the "design by me, code by AI" workflow.
