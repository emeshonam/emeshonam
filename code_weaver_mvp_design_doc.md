# Black Hole: Code Weaver - MVP Design Document

## 1. Game Title
Black Hole: Code Weaver

## 2. Logline
You are a digital entity navigating a universe where rogue "Black Holes" are consuming raw code, the fabric of reality. You must weave together fragmented code snippets, using their inherent "gravity" to solve puzzles, stabilize anomalies, and prevent total systemic collapse.

## 3. Detailed Gameplay Loop (for MVP)

1.  **Level Entry:** Player entity materializes in a small, contained 2D level/area. The environment is clearly defined with boundaries.
2.  **Objective Presentation:** A simple UI text element displays the current objective (e.g., "Activate Energy Conduit," "Bridge Data Gap," "Stabilize Rift_01").
3.  **Identify Resources:**
    *   Player observes several "Code Fragments" scattered or pre-placed in the level.
    *   Player identifies "Anchor Points" – static locations where fragments need to be connected or which influence fragment behavior.
4.  **Fragment Interaction:**
    *   Player (represented by a simple cursor or a small avatar) clicks-and-drags (or uses keyboard/controller to select and move) a Code Fragment.
    *   While being dragged, a fragment might visually indicate its potential gravitational interactions with other nearby fragments or anchor points (e.g., subtle glow, connecting lines).
    *   Player releases the fragment.
5.  **Gravity Mechanics:**
    *   Once released, the fragment is influenced by its defined "gravity" rules and the proximity of other fragments or anchor points.
    *   It may move towards, away from, or align with other elements.
    *   The goal is not twitch skill but thoughtful placement, letting the gravity system do the work.
6.  **Sequence Completion & Objective Achievement:**
    *   When a predefined sequence or configuration of Code Fragments is correctly assembled (e.g., Fragment A -> Fragment B -> Anchor X), a visual and auditory cue signals success.
    *   The objective is marked as complete.
7.  **Level Completion / Progression:**
    *   For the MVP, completing the single objective might simply display a "Level Complete" message.
    *   In a slightly larger scope, it could unlock a new, slightly more complex area or the next puzzle.

## 4. Core "Code Fragment" Types for MVP (3 types)

For the MVP, we'll define three distinct fragment types to allow for basic puzzle complexity.

*   **Type A: "Initializer" Fragment**
    *   **Visual Cue:**
        *   Shape: Square with rounded corners.
        *   Color: Bright Cyan (#00FFFF).
        *   Symbol: An animated, simple "play" icon (▶) or an opening curly brace `{` that pulses gently.
    *   **Gravity Rule:** "Strongly attracts 'Type B' fragments. Weakly repels 'Type C' fragments. Neutral to other 'Type A' fragments. Seeks 'Anchor Alpha' points."

*   **Type B: "Connector" Fragment**
    *   **Visual Cue:**
        *   Shape: Rectangle (like a data bus or link).
        *   Color: Vibrant Magenta (#FF00FF).
        *   Symbol: A series of three animated dots (...) or a double-ended arrow (↔) that shimmers.
    *   **Gravity Rule:** "Moderately attracted to 'Type A' and other 'Type B' fragments. Neutral to 'Type C' fragments. Needs to be bridged between an 'Initializer' (A) and a 'Terminator' (C) or specific 'Anchor Beta' points."

*   **Type C: "Terminator" Fragment**
    *   **Visual Cue:**
        *   Shape: Circle.
        *   Color: Bright Yellow (#FFFF00).
        *   Symbol: An animated "stop" icon (■) or a closing curly brace `}` that glows.
    *   **Gravity Rule:** "Strongly attracted to 'Type B' fragments if an 'Initializer' (A) is already linked to that B. Strongly repels other 'Type C' fragments. Seeks 'Anchor Gamma' points if a B-A link is active."

## 5. Puzzle Examples for MVP (1 simple puzzle)

**Puzzle 1: "Activate the Data Conduit"**

*   **Objective:** "Connect the Initializer to the Conduit Anchor to restore data flow."
*   **Level Layout:**
    *   One "Anchor Alpha" (visualized as a cyan receptacle) on one side of a small gap.
    *   A small, passive "Black Hole" visual element is nearby, but not directly in the solution path for this MVP puzzle (more for atmospheric effect or a hint of later danger).
*   **Fragments Available:**
    *   1x "Initializer" Fragment (Type A)
    *   1x "Connector" Fragment (Type B)
    *   1x "Terminator" Fragment (Type C) - *Initially, this might seem like a red herring or for a more complex version of the puzzle, but its repulsive effect could be used to nudge other fragments if the player is clever.*
*   **Intended Solution:**
    1.  Player picks up the "Initializer" (Type A).
    2.  Player releases the "Initializer" (Type A) near the "Anchor Alpha." Due to its gravity rule ("Seeks 'Anchor Alpha' points"), it will snap or drift towards the anchor.
    3.  *(For this very simple MVP puzzle, we might simplify and say the Type A fragment alone connecting to Anchor Alpha is enough. OR, for slightly more complexity requiring two fragments...)*
    4.  Player picks up the "Connector" (Type B).
    5.  Player releases the "Connector" (Type B) near the now-placed "Initializer" (Type A). The "Initializer" (Type A) strongly attracts "Type B," so the "Connector" (Type B) will link up to it.
    6.  If "Anchor Alpha" requires both A and B (e.g., A snaps to one side, B snaps to A, completing a bridge *to* the anchor), the puzzle completes.
*   **Gravity in Action:**
    *   The "Initializer" (A) actively pulls the "Connector" (B) towards itself.
    *   The "Terminator" (C), if placed too close to A initially, would be repelled, teaching the player about that interaction.

## 6. Visual Style Deep Dive

*   **Environment:**
    *   Dark, near-black background (#0A0A10).
    *   A subtle, underlying grid (thin lines, glowing a darker shade of cyan or grey, e.g., #103040).
    *   Floating, slow-moving "data streams" or particle effects in the distant background layers (parallax scrolling) to give depth and a sense of a living digital space. These could be faint lines of light or abstract glyphs.
*   **Code Fragments:**
    *   Geometric shapes as defined (Square/Cyan, Rectangle/Magenta, Circle/Yellow).
    *   Matte color for the main body, but with a glowing edge or outline in their primary color.
    *   Internal animated glyphs should be simple, white, or a lighter shade of their primary color, clearly visible. Animation should be a slow, continuous pulse or shimmer.
    *   When "active" (being dragged, or successfully connected), their glow intensity and animation speed could increase slightly.
*   **Black Holes (MVP):**
    *   A 2D sprite-based swirling vortex of dark purple and black particles.
    *   Subtle distortion/glitch shader effect around its perimeter.
    *   When a (non-solution) fragment gets too close and is "consumed," a quick visual glitch (like a TV static burst) and particle splash.
*   **UI (Minimalist):**
    *   Objective Text: Top-center or top-left of the screen. Clean, sans-serif font (e.g., Montserrat, Open Sans) in a light grey or white.
    *   Fragment Inventory (if player can "hold" fragments): Simple icons of the held fragments at the bottom of the screen. For MVP, player might only drag one at a time, so no complex inventory needed.
    *   No health bars, scores, or timers for MVP.
*   **Effects:**
    *   **Connection:** When fragments correctly link, a bright line of light (matching the Initializer's color, then perhaps blending if multiple types connect) briefly connects their centers. A soft energy surge or pulse emanates from the connection point.
    *   **Repulsion:** A subtle shimmer or force-field like effect when fragments repel.
    *   **Anchor Point Activation:** The anchor point itself might glow brighter or change its internal pattern when a correct fragment is attached.

## 7. Sound Design Direction (MVP)

*   **Ambient:** A low, continuous digital hum (e.g., a deep synth pad with slow LFO modulation). Occasional, subtle, high-frequency "data chitters" or soft digital blips, panned to create space.
*   **Fragments:**
    *   **Pick-up:** Soft, distinct "thwick" or "swoosh" with a slight tonal quality unique to the fragment type.
    *   **Release:** Gentle "thump" or "clack."
    *   **Active Hum:** When a fragment is near another it can interact with, it emits a faint, type-specific hum or tone (e.g., Type A a clear sine wave, Type B a slightly detuned saw wave, Type C a brighter, square wave). This helps players identify potential connections.
*   **Black Hole:**
    *   A constant, low-frequency ominous thrum or rumble that subtly intensifies if the player gets very close with a fragment.
    *   **Fragment Consumption:** A sharp, digital "crunch" or "glitch" sound, followed by a quick fade of the consumed fragment's hum.
*   **Success/Puzzle Completion:**
    *   A pleasing, resonant chime sequence or a warm synth swell. Could be a short, harmonious chord.
    *   Visual connection effects are accompanied by whooshes or light energy sounds.
*   **UI Sounds:** Minimal clicks for any button interactions (not many in MVP).

## 8. MVP Scope (Key Features for first GitHub version)

*   **Playable Scene:** One small, self-contained level.
*   **Core Fragment Mechanics:**
    *   2-3 defined Code Fragment types implemented.
    *   Basic "gravity" rules (attract/repel/seek specific anchors) for these types are functional.
*   **Player Interaction:**
    *   Ability to select, drag, and release Code Fragments.
*   **Puzzle Logic:**
    *   1-2 simple, solvable puzzles using the defined fragments and their gravity interactions.
    *   Clear win condition for each puzzle.
*   **Visual Feedback:**
    *   Distinct visuals for fragment types.
    *   Visual indication of fragment interaction (e.g., movement based on gravity).
    *   Clear visual effect for successful puzzle completion.
*   **Audio Feedback:**
    *   Placeholder sounds for fragment interaction, success, and ambient background.
*   **Black Hole (Placeholder):**
    *   A simple visual representation of a Black Hole, even if it's not fully interactive in the first puzzle (e.g., it's just an obstacle or background element). Its consumption mechanic can be added later.
*   **Basic UI:** Display current objective.

## 9. Further AI Integration Ideas (Specific to MVP development)

*   **AI for Code Snippet Generation (Game Dev - Primary Focus):**
    *   **Tool:** GitHub Copilot, ChatGPT (Code Interpreter/GPT-4 for logic), or other IDE-integrated AI assistants.
    *   **Engine/Language:** (User to specify, e.g., Python with Pygame, JavaScript with Phaser/PixiJS, Godot with GDScript, Unity with C#).
    *   **Application:**
        *   Generating boilerplate code for game states (e.g., main menu, gameplay, game over).
        *   Drafting the fragment class/object structure.
        *   Implementing basic physics for fragment movement (e.g., "move X towards Y at Z speed").
        *   Creating the puzzle state manager (checking for win conditions).
        *   Setting up the drag-and-drop interaction logic.
        *   **Prompt Example (for Copilot/ChatGPT):** "Write a Python Pygame function to make `fragment_A` move towards `fragment_B` if they are within `detection_radius`. `fragment_A` has a `gravity_strength` attribute."
*   **AI for Visual Asset Ideation (Secondary Focus):**
    *   **Tool:** Midjourney, DALL-E 3, Stable Diffusion.
    *   **Application:**
        *   Generating diverse concepts for the geometric shapes and internal glyphs of Code Fragments. (e.g., "glowing abstract square data fragment, cyan, minimalist sci-fi UI element").
        *   Visualizing the "data stream" environment or grid backgrounds. (e.g., "dark abstract digital environment, glowing grid lines, data particles, parallax layers, tron style").
        *   Concepts for the Black Hole's swirling particle effect.
    *   **Process:** Use AI-generated images as inspiration, then manually create simplified, game-ready assets using vector or pixel art tools (e.g., Inkscape, Krita, Aseprite). This maintains the "design by me" aspect.
*   **AI for Sound Effect Generation (Tertiary/Placeholder Focus):**
    *   **Tool:** Zapsplat AI, ChipTone (for retro sounds), or other AI SFX generators.
    *   **Application:**
        *   Generating initial placeholder sounds for fragment pick-up, release, connection success, and ambient hums.
        *   Creating basic glitch or consumption sounds for the Black Hole.
    *   **Process:** Use these as temporary assets. Plan to refine or replace them with custom-designed sounds later for better thematic cohesion, but AI can help get the MVP functional quickly.
*   **AI for Puzzle Idea Generation (Conceptual):**
    *   **Tool:** ChatGPT or similar LLM.
    *   **Application:** Describe the fragment types and their rules to an LLM and ask it to suggest simple puzzle configurations or challenges.
    *   **Prompt Example:** "Given three types of game objects: A (attracts B), B (attracts A and C), C (attracted by B if A is present). Design a simple puzzle where the player must connect A, B, and C to an anchor point X using these rules in a small level."
    *   **Process:** Use AI suggestions as a starting point for your own puzzle designs.

This document should provide a solid foundation for developing the MVP of "Black Hole: Code Weaver."
