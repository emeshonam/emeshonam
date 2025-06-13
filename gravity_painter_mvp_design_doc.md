# Gravity Painter - MVP Design Document

## 1. Game Title
Gravity Painter

## 2. Logline
A serene, physics-based puzzle game where players use gravitational forces to guide streams of "paint" through abstract, beautiful levels, creating art as they solve challenges.

## 3. Detailed Gameplay Loop (for MVP)

1.  **Level Start:** The level loads, presenting one or more "Paint Emitters" and one or more "Target Basins" at fixed positions on the canvas. The player's available "Gravity Sources" (e.g., 2 Attractors, 1 Repulsor) are shown in a UI palette.
2.  **Gravity Source Placement:**
    *   Player selects an Attractor or Repulsor from the palette.
    *   Player clicks/taps on the canvas to place the selected gravity source.
    *   Player might be able to adjust the source's position (drag) or basic properties (strength/radius via a simple UI interaction) before finalizing placement, within their limited count.
3.  **Initiate Paint Flow:**
    *   Player clicks a "Start Flow" button (or paint flow begins automatically after a short delay or once all placeable sources are used).
4.  **Paint Dynamics:**
    *   Paint particles begin to flow from the Paint Emitter(s).
    *   The trajectory of the paint particles is influenced by the gravitational fields of the placed Attractors and Repulsors, and any static level obstacles (if any in MVP).
    *   Particles interact simply with level boundaries (e.g., stop or bounce slightly).
5.  **Filling Basins (Objective):**
    *   The primary objective is to guide a sufficient quantity/percentage of paint from the correct emitter(s) into their corresponding Target Basin(s).
    *   Basins visually fill up, and a progress indicator might update.
6.  **Level Completion:**
    *   Once all designated Target Basins are adequately filled, the paint flow might stop, and a "Level Complete" message is displayed.
    *   The next level (if available) or a "return to menu" option becomes available.
7.  **Reset/Retry:** Player can reset the level at any time to clear placed gravity sources and paint, allowing for a new attempt.

## 4. Core Elements for MVP

*   **Paint Emitter (1 type for MVP):**
    *   **Visuals:** A simple, fixed geometric outlet (e.g., a small circle or nozzle) on the canvas. May have a subtle animation indicating it's ready to emit. Color-coded to match the paint it emits.
    *   **Properties:**
        *   **Paint Color:** Fixed color for MVP (e.g., vibrant blue).
        *   **Flow Rate:** Constant rate of particle emission (e.g., X particles per second).
        *   **Emission Angle:** Fixed direction of initial paint flow.

*   **Target Basin (1 type for MVP):**
    *   **Visuals:** A defined area or receptacle on the canvas (e.g., a semi-circular basin or a outlined shape). Color-coded to match the paint color it's intended to receive.
    *   **Capacity:** A set number of paint particles it needs to collect.
    *   **Fill Indication:** Visually fills with the paint color as particles enter. A simple progress bar UI element might also be linked to it. When full, it might glow or have a checkmark appear.

*   **Gravity Sources (2 types for MVP):**
    *   **Attractor:**
        *   **Visuals:** A distinct geometric shape (e.g., a filled circle with inward-pointing arrows or a subtle vortex icon). Perhaps a warm color like orange or yellow.
        *   **Properties:**
            *   **Strength:** A default positive value determining the force of attraction. (Adjustable by player in later versions, fixed for MVP or selectable from a few presets).
            *   **Radius of Effect:** A visible circle indicating its area of influence. Paint particles outside this radius are not affected.
    *   **Repulsor:**
        *   **Visuals:** A different geometric shape (e.g., a filled square with outward-pointing arrows or an X icon). Perhaps a cool color like purple or teal.
        *   **Properties:**
            *   **Strength:** A default negative value (or positive, interpreted as repulsion) determining the force.
            *   **Radius of Effect:** A visible circle indicating its area of influence.

*   **Paint Particles:**
    *   **Visuals:** Small, circular sprites. Their color matches the emitter. May have a slight glow or a very short trail to enhance the fluid feel.
    *   **Physics Behavior:**
        *   Affected by the sum of forces from nearby Attractors/Repulsors.
        *   Simple collision with level boundaries (stop or slide along).
        *   No particle-to-particle collision for MVP to keep performance simple.
        *   A lifespan after which they disappear if not collected, to prevent clutter (optional for MVP).

## 5. Puzzle Example for MVP

**Puzzle 1: "Simple Curve"**

*   **Layout:**
    *   **Canvas:** A 16:9 rectangular area.
    *   **Paint Emitter (Blue):** Located top-left, emitting blue paint downwards.
    *   **Target Basin (Blue):** Located bottom-left, needing blue paint.
    *   **Obstacle:** A simple static rectangular block/wall positioned directly between the emitter and the basin, slightly to the right, preventing a straight shot.
*   **Available Gravity Sources:** 1 Attractor, 0 Repulsors.
*   **Objective:** Guide the blue paint from the emitter into the target basin, around the obstacle.
*   **Possible Solution:**
    1.  The player observes the direct path is blocked.
    2.  The player selects the Attractor.
    3.  The player places the Attractor to the left of the obstacle, slightly below the emitter. The Attractor's radius of effect should be visible.
    4.  When paint flow starts, particles are emitted downwards. As they approach the Attractor, their path is pulled to the left, creating a curve.
    5.  The strength and position of the Attractor are key: too weak or too far, and the paint won't curve enough; too strong or too close, and the paint might overshoot or get stuck orbiting the Attractor.
    6.  The paint, having curved around the obstacle, now flows downwards into the Target Basin.
    7.  Once the basin collects enough particles, the level is complete.

## 6. Visual Style Deep Dive

*   **Environment/Canvas:**
    *   **Background:** Clean, minimalist. Off-white, light grey, or a desaturated color. Could have a subtle texture like fine paper, canvas, or smooth stone.
    *   **Boundaries:** Clearly defined but unobtrusive lines or slightly darker shaded areas.
    *   **Abstract Backgrounds:** (Optional for MVP, more for polish) Very subtle, slowly shifting abstract color washes or geometric patterns in the far background, ensuring they don't distract from the gameplay.
*   **Paint:**
    *   **Appearance:** Appears as a stream of individual particles that visually blend into a fluid line. Vibrant, clear colors (e.g., a primary blue for the first emitter).
    *   **Effects:** A slight bloom effect on particles to make them feel more like liquid light or ink. Short, fading trails can enhance the sense of motion.
*   **Gravity Sources:**
    *   **Attractor:** E.g., a bright orange circle with a subtle internal animation suggesting inward pull (spiraling dots, pulsing glow).
    *   **Repulsor:** E.g., a cool blue or purple square/diamond with an animation suggesting outward push (expanding rings, pulsing outward glow).
    *   **Visual Feedback:** When placing, a translucent circle shows the radius of effect. Strength could be indicated by the intensity of its core glow or size of its central icon.
*   **UI (Minimalist & Clean):**
    *   **Palette:** Bottom or side of the screen. Simple icons for Attractor/Repulsor, showing quantity available.
    *   **Buttons:** "Start Flow," "Reset Level," "Pause/Menu." Clean, sans-serif font, possibly icon-based.
    *   **Progress Bars:** For Target Basins, visually integrated near the basin or as a small overlay. The bar fills with the paint color.
    *   Overall UI aesthetic should be non-intrusive, using soft greys or colors that complement the canvas.

## 7. Sound Design Direction (MVP)

*   **Ambient:**
    *   Calm, meditative background music (e.g., soft piano, gentle synth pads, ambient textures).
    *   Alternatively, very subtle environmental sounds like soft wind or distant chimes if music is too much.
*   **Paint Flow:**
    *   Soft, continuous liquid sound when paint is flowing (e.g., gentle stream, soft bubbling). Volume might subtly increase with flow rate.
*   **Gravity Sources:**
    *   **Placement:** A distinct, satisfying sound when a source is placed on the canvas (e.g., a soft "thud" with a slight tonal element).
    *   **Active Hum:** A very gentle, low-frequency hum or tonal drone when sources are active and influencing paint. Attractors and Repulsors could have slightly different hum characteristics.
*   **Target Basins & Success:**
    *   **Paint Entry:** Soft, pleasing "bloop" or "splash" sounds as individual paint particles (or small groups) enter a basin.
    *   **Basin Full:** A clear, harmonious chime or swell when a basin reaches its target capacity.
    *   **Level Complete:** A more significant, positive musical flourish or a series of ascending chimes.
*   **UI Sounds:** Minimal, soft clicks for button presses.

## 8. MVP Scope (Key Features for first GitHub version)

*   **Playable Scene:** One small, self-contained level.
    *   1-2 Paint Emitters.
    *   1-2 Target Basins.
    *   Optional: 1 simple static obstacle.
*   **Core Tools:**
    *   Functional Attractor tool (placeable, affects paint).
    *   Functional Repulsor tool (placeable, affects paint).
    *   Limited number of each tool available per level.
*   **Paint Simulation:**
    *   Basic paint particle emission from emitters.
    *   Particles correctly influenced by Attractor/Repulsor forces.
    *   Simple collision/interaction with level boundaries.
*   **Win Condition:**
    *   Target Basins detect paint collection.
    *   Level completes when designated basin(s) are filled to capacity.
*   **Visual Feedback:**
    *   Distinct visuals for emitters, basins, paint, and gravity sources.
    *   Visual indication of paint flow and interaction with gravity.
    *   Basins visually fill up.
*   **Audio Feedback (Placeholders acceptable):**
    *   Sounds for paint flow, source placement, basin filling, and level completion.
*   **Basic UI:**
    *   Display available gravity sources.
    *   Button to start/restart paint flow.
    *   Indication of level completion.

## 9. Further AI Integration Ideas (Specific to MVP development)

*   **AI for Physics Code (Game Dev):**
    *   **Tool:** GitHub Copilot, ChatGPT, etc.
    *   **Engine/Language:** (User to specify, e.g., Python with Pygame/Pymunk, JavaScript with Matter.js, Godot with GDScript physics, Unity with C#).
    *   **Application:**
        *   Generating basic particle class structure.
        *   Implementing vector math for gravity calculations (force accumulation, applying force to velocity).
        *   Drafting simple boundary collision response.
        *   **Prompt Example:** "Write a GDScript function for a `Particle` node that updates its velocity based on a list of `GravitySource` nodes, considering their strength and radius."
*   **AI for Level Layout Ideation (Conceptual):**
    *   **Tool:** ChatGPT or similar LLM.
    *   **Application:** Describe the game mechanics and ask for simple puzzle layouts. "Suggest a simple level layout for Gravity Painter with one emitter, one basin, and one attractor, requiring a curved path."
    *   **Process:** Use AI suggestions as a starting point for manual design and refinement.
*   **AI for Color Palette Suggestion:**
    *   **Tool:** Adobe Color (AI suggestions), Colormind.io, or even prompting image generation AIs for "harmonious abstract color palettes."
    *   **Application:** Generate or discover pleasing color combinations for paint colors, backgrounds, UI accents, and gravity source visuals.
    *   **Process:** You curate and select palettes that fit the desired serene and artistic mood.
*   **AI for Visual Effect Shaders (Conceptual, likely post-MVP unless using advanced engine skills):**
    *   **Tool:** ShaderToy (for inspiration), AI tools that can generate GLSL/HLSL snippets (e.g., prompting GPT-4 for shader logic).
    *   **Application:** Drafting basic shader code for paint effects like trails, bloom, or the visual appearance of gravity source radii.
    *   **Process:** This is more advanced; for MVP, simple sprite-based effects are likely sufficient. AI can help explore possibilities for later polish.
*   **AI for Sound Effect Ideation/Placeholders:**
    *   **Tool:** AI sound effect generators (e.g., Zapsplat AI, etc.).
    *   **Application:** Generating placeholder sounds for paint flow, chimes, or ambient textures.
    *   **Process:** Use as temporary assets, to be refined or replaced by custom sound design.

This design document should provide a clear path for developing the Gravity Painter MVP.
