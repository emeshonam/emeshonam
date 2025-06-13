# TypoGlyph: The Animated Word Puzzle - MVP Design Document

## 1. Game Title
TypoGlyph: The Animated Word Puzzle

## 2. Logline
A dynamic puzzle game where players manipulate animated letterforms (TypoGlyphs) that have unique behavioral properties, arranging them to form specific words or solve typographic challenges.

## 3. Detailed Gameplay Loop (for MVP)

1.  **Level Start:**
    *   The level begins, displaying a clear "Target Word" (e.g., "CAT") at the top or side of the screen.
    *   A collection of TypoGlyph letters, including those needed for the target word and possibly 1-2 distractor letters, are presented in a jumbled arrangement on the main play area or in a "holding pen."
2.  **Player Interaction:**
    *   Player uses a mouse click/drag (or touch) to select and move TypoGlyphs around the play area.
    *   A simple secondary interaction like a "nudge" (a small push applied to a glyph) or a "rotate" (90-degree increments if applicable to the letter's physics) might be available via a right-click or a key press while a glyph is selected. For MVP, drag-and-drop is primary.
3.  **TypoGlyph Behavior:**
    *   Each TypoGlyph exhibits its unique physical property or animation continuously or upon interaction (e.g., a 'C' might wobble or roll when idle, an 'O' might bounce noticeably when dropped).
    *   These properties influence how letters can be moved, stacked, or positioned.
4.  **Arrangement & Objective:**
    *   The player's goal is to move the correct TypoGlyphs into a designated "Solution Zone."
    *   The letters must be arranged in the correct sequence to spell the Target Word.
5.  **Physics & Interaction for Solution:**
    *   Players might need to leverage the unique properties of the TypoGlyphs to maneuver them into the Solution Zone. For example, bouncing a letter off another, using a stable letter as a temporary platform for a smaller one, or rolling a letter into place.
    *   Simple 2D physics apply (gravity, collision between glyphs and with level boundaries).
6.  **Level Completion:**
    *   Once the correct TypoGlyphs are in the Solution Zone in the correct order and stable for a brief moment, the game recognizes the solution.
    *   Visual and auditory feedback confirms the word is correctly formed.
    *   A "Level Complete" message appears, and the player can proceed to the next puzzle (or a "Thanks for playing MVP" screen).

## 4. Core "TypoGlyph" Elements for MVP (3-4 example letters)

*   **General Visual Design for TypoGlyphs:**
    *   Font Style: Chunky, sans-serif, slightly rounded for a friendly, tactile feel (e.g., a custom design inspired by fonts like Fredoka One or Nunito).
    *   Color: Each letter type has a distinct primary color, but this can have slight variations or textures. For MVP, solid colors are fine.
    *   Animation: Simple, looping animations that hint at their property.

*   **Example TypoGlyphs for MVP:**

    *   **Letter 'A': The Anchor**
        *   **Visual Design:** Bright Red. Appears solid and weighty. Minimal animation, perhaps a slow, subtle "breathing" pulse.
        *   **Unique Property/Behavior:** Heavy and very stable. Difficult to knock over. Does not roll. Other letters can be reliably rested against it or (if 'A' is wide enough) briefly on top of its apex. Low bounciness.

    *   **Letter 'T': The Tiny Table**
        *   **Visual Design:** Forest Green. Standard 'T' shape. Its horizontal bar might have a slightly flatter, more defined top surface. Animation could be a slight "settling" when it lands.
        *   **Unique Property/Behavior:** Moderately stable. Its top horizontal bar can act as a small platform for other smaller/lighter letters if they are carefully placed. Can be tipped over with enough force.

    *   **Letter 'O': The Orb Roller**
        *   **Visual Design:** Bright Blue. Perfectly round 'O'. Animation could be a constant, gentle wobble or a subtle internal swirl.
        *   **Unique Property/Behavior:** Rolls very easily on any surface. Highly bouncy when dropped or colliding with other objects. Difficult to keep stationary unless contained or balanced.

    *   **Letter 'S': The Slitherer**
        *   **Visual Design:** Yellow. Classic 'S' curve. Animation could be a very slow, subtle side-to-side undulation or "slithering" motion.
        *   **Unique Property/Behavior:** Low friction. Tends to slide easily, especially on other letters or inclines. Can fit into narrower gaps due to its curves. Not very bouncy.

*   **Solution Zone:**
    *   **Visuals:** A clearly demarcated rectangular area on the canvas, perhaps with a slightly different background color or a glowing outline. It might have faint placeholders or guides for the number of letters in the target word (e.g., `_ _ _` for a 3-letter word).
    *   **Detection Logic:** Detects which TypoGlyphs are within its boundaries and in what order (left-to-right). Checks against the Target Word for a match. Requires letters to be relatively stable (not actively flying around) for a second to confirm.

## 5. Puzzle Example for MVP

**Puzzle 1: "TOP"**

*   **Target Word:** "TOP"
*   **Letters Available:**
    *   1x 'T' (Green, Tiny Table)
    *   1x 'O' (Blue, Orb Roller)
    *   1x 'P' (Purple, "Plummet" - heavy, not bouncy, similar to 'A' but perhaps taller/thinner for MVP)
    *   (Distractor) 1x 'S' (Yellow, Slitherer)
*   **Layout:**
    *   The Solution Zone is a slightly elevated platform, just high enough that the 'O' cannot easily roll into it from the main floor without assistance.
    *   Letters 'T', 'O', 'P', 'S' are scattered on the main floor area.
*   **Objective:** Spell "TOP" in the Solution Zone.
*   **Possible Solution Path using Unique Properties:**
    1.  Player identifies the need to get 'T', 'O', and 'P' into the solution zone.
    2.  The 'P' (Plummet) can be dragged and dropped into the solution zone easily.
    3.  The 'T' (Tiny Table) can also be dragged and dropped.
    4.  The 'O' (Orb Roller) is tricky. If simply dragged to the edge of the elevated Solution Zone, it might roll away or not have enough momentum to get up.
    5.  **Leveraging Properties:** The player could place the 'T' first. Then, drag the 'O' and try to make it bounce off the 'P' (if 'P' is bouncy, or if 'O' itself is bouncy enough) or another surface to get it onto the 'T' or directly into the zone.
    6.  Alternatively, if the Solution Zone platform has a slight ramp or a small gap, the 'S' (Slitherer) might be used to nudge the 'O' or create a temporary bridge, though for "TOP" it's less direct. A more likely use of 'S' as a distractor here.
    7.  A simpler solution for MVP: The player uses the 'T' as a ramp. They place the 'T' so its base is on the floor and its top arm leans against the Solution Zone platform. Then, they roll the 'O' up the stem of the 'T'.
    8.  Once 'T', 'O', 'P' are in order in the zone, the level completes.

## 6. Visual Style Deep Dive

*   **Environment/Canvas:**
    *   Clean, minimalist, bright. Background could be a soft off-white, light grey, or a muted pastel.
    *   Subtle grid lines or a texture like a high-quality artboard, drafting table, or a smooth wooden surface.
    *   No distracting background elements. Focus is entirely on the TypoGlyphs.
*   **TypoGlyphs:**
    *   **Form:** Chunky, 3D-esque (even if rendered in 2D with clever shading/highlights), tactile, and appealing. Rounded edges are preferred over sharp ones.
    *   **Font Inspiration:** Based on friendly, geometric, or humanist sans-serif fonts (e.g., Cooper Black for chunkiness, Gill Sans for humanist curves, Futura for geometry). Consistency in the foundational font style is key, even if individual letters have unique flair.
    *   **Color:** Each letter type (A, B, C...) should have a consistent, distinct primary color for easy identification. Small variations in shade or subtle patterns/textures on the surface are possible for polish but not MVP.
    *   **Animation:** Animations should be simple, clear, and directly reflective of their unique property (e.g., an 'O' slightly squashes and stretches as it bounces, an 'S' has a gentle, continuous slithering path animation).
*   **UI (User Interface):**
    *   **Target Word Display:** Prominently displayed, large, clear, sans-serif font.
    *   **Available Letters/Holding Pen (Optional for MVP):** If not all letters start in the main play area, a clean sidebar or bottom bar showing available glyphs.
    *   **Buttons:** "Reset Level," "Pause/Menu." Minimalist icons or clean text buttons.
    *   Overall UI should feel integrated, perhaps using colors and shapes that echo the TypoGlyph designs.

## 7. Sound Design Direction (MVP)

*   **Ambient:**
    *   Quiet, focused, and slightly playful.
    *   Subtle background sounds suggesting a creative space: very soft sounds of sketching, a distant page turn, a quiet click of a mouse, or faint, abstract tones. Avoid anything too distracting.
*   **TypoGlyph Interaction:**
    *   **Selection/Drag:** A soft, satisfying "grab" or "pop" sound when a letter is picked up. A gentle dragging sound if it's a longer drag.
    *   **Movement/Placement:** Soft "thud" or "clack" when placed, with weight variations (heavier letters like 'A' have a deeper sound than lighter ones).
    *   **Collision:** Unique collision sounds based on material (e.g., if they are meant to feel like wood, plastic, or rubber). For MVP, a generic "knock" that varies slightly by letter weight.
    *   **Property Activation:**
        *   'O' (Orb Roller): A "boing" or rubbery bounce sound. A soft rolling sound.
        *   'A' (Anchor): A solid, low "thump" when it lands.
        *   'T' (Tiny Table): A slightly lighter "clack" than 'A'.
        *   'S' (Slitherer): A soft "swish" or "slide" sound.
*   **Solution Zone & Success:**
    *   **Letter Placed Correctly:** A positive, gentle chime or "click-in-place" sound when a correct letter is placed in the correct slot in the Solution Zone.
    *   **Word Completion:** A more significant, multi-toned fanfare, a series of ascending pleasant chimes, or a satisfying "completion" swish with accompanying visual flourish.
*   **UI Sounds:** Minimal, soft, and non-intrusive clicks for button presses.

## 8. MVP Scope (Key Features for first GitHub version)

*   **Playable Scene:** One small, self-contained level.
*   **Target Word:** One simple target word (3-4 letters, e.g., "TOP", "CAT").
*   **TypoGlyphs:**
    *   3-4 defined TypoGlyph letter types (e.g., A, T, O, S or P) with distinct visual designs.
    *   Each implemented with its basic unique physical property/animation.
*   **Player Interaction:**
    *   Ability to select, drag, and drop TypoGlyphs.
    *   (Optional MVP Stretch) Simple "nudge" or "rotate" if easily implemented.
*   **Core Mechanics:**
    *   Basic 2D physics (gravity, collision between glyphs, collision with boundaries).
    *   Functional Solution Zone that detects when the Target Word is correctly spelled in sequence.
*   **Visual Feedback:**
    *   Distinct visuals for each TypoGlyph type.
    *   Animation/behavior reflecting glyph properties.
    *   Clear indication of the Solution Zone.
    *   Visual confirmation of word completion.
*   **Audio Feedback (Placeholders acceptable):**
    *   Sounds for basic interactions (pickup, drop, collision).
    *   Sound for successful word completion.
*   **Basic UI:**
    *   Display Target Word.
    *   "Reset Level" button.

## 9. Further AI Integration Ideas (Specific to MVP development)

*   **AI for Letter Animation States (Conceptual/Game Dev):**
    *   **Tool:** LLMs for code logic (e.g., ChatGPT, Copilot), potentially AI-assisted animation tools if available for chosen engine (though less common for direct code generation of complex animation states).
    *   **Application:** For simple states like "wobble" or "pulse," describe the desired effect to an LLM to get pseudocode or actual code snippets for implementing this with timers or simple math functions in the game engine's scripting language.
    *   **Prompt Example:** "Generate GDScript code for a Node2D that makes it gently wobble left and right around its starting position using a sine wave."
*   **AI for Physics Behavior (Game Dev - Primary Focus):**
    *   **Tool:** GitHub Copilot, ChatGPT, etc.
    *   **Engine/Language:** (User to specify, e.g., Godot with GDScript, Unity with C#, Phaser with Matter.js/Arcade Physics).
    *   **Application:**
        *   Generating boilerplate for rigid body physics setup for each letter type.
        *   Implementing different physical properties like mass, friction, bounciness.
        *   Coding the rolling behavior for 'O' vs. the static nature of 'A'.
        *   **Prompt Example (for Copilot/ChatGPT):** "Using Godot GDScript, how do I set up a RigidBody2D for a character 'O' to make it roll easily and be very bouncy, while another character 'A' should be heavy and not bounce?"
*   **AI for Word List Generation:**
    *   **Tool:** LLMs like ChatGPT.
    *   **Application:** Generate lists of simple, common 3-4 letter English words suitable for early puzzle levels. Filter for age-appropriateness if targeting younger audiences.
    *   **Prompt Example:** "List 50 common, simple 3-letter English words appropriate for a children's word puzzle game."
*   **AI for Puzzle Layout Ideas (Conceptual):**
    *   **Tool:** ChatGPT or similar LLM.
    *   **Application:** Describe the available TypoGlyphs, their properties, and a target word. Ask the LLM to suggest a simple spatial arrangement or a small challenge that would require using the glyph properties.
    *   **Prompt Example:** "Design a simple puzzle for the word 'CAT'. Available letters: 'C' (rolls), 'A' (stable), 'T' (platform). The solution zone is slightly elevated. How can their properties be used?"
    *   **Process:** Use AI suggestions as a spark for manual design and refinement, ensuring the puzzles are fun and make sense.
*   **AI for Visual Style Ideation:**
    *   **Tool:** Midjourney, DALL-E.
    *   **Application:** Generate visual concepts for the "chunky, tactile" letterforms or the "minimalist artboard" environment.
    *   **Prompt Example:** "Minimalist game level, typography puzzle, chunky colorful 3D letters on a clean artboard background, soft lighting."
    *   **Process:** Use for inspiration. Manually create game-ready assets based on these ideas.

This document aims to provide a clear blueprint for the TypoGlyph MVP.
