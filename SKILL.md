---
name: anime-fight-no-ip-infringement
description: Named "Anime Fight No IP Infringement". Use this when writing, scrubbing, or generating anime fight or character prompts for Kling 4.5 Preview, Higgsfield Anime Studio, or strict video models to avoid IP/copyright and NSFW/safety rejections and hit viral X 32-shot / 5-act physical theatrical 2D sakuga quality.
---

# Anime Fight — No IP Infringement (Kling 4.5 Preview & Higgsfield)

Use this skill whenever writing, scrubbing, or troubleshooting anime fight or character prompts for Kling 4.5 Preview, Higgsfield Anime Studio (`animation_studio_video`), or other strict video models so generations clear both IP/copyright and safety ("NSFW" / "Restricted content detected") filters and hit **viral X / billion-dollar theatrical 2D sakuga movie-budget VFX** quality (modeled on @Arvin010717's 32-shot Kling 4.5 blueprint, @NyxNovaVA's Pokémon Generations transformation lock, and @simtaxomax / @BaoDou3772's close-quarters sakuga breakdowns).

---

## Core Prompting Ruleset (V2 — Moderation-Safe)

Why prompts get rejected:
Kling 4.5 Preview runs both a strict IP/copyright classifier (on recognizable anime characters, series, and named attacks) and a sensitive safety classifier (on physical phrasing and negative-prompt keywords). On wrappers like Higgsfield, both often surface as a generic "NSFW" or "Restricted content detected" error and refund credits. Follow these rules on every prompt and reference image.

### 1. Zero IP, Character, or Series Names
- Never include copyrighted character names, anime titles, studios, factions, or signature locations anywhere in the prompt, title, or metadata.
- Assign each character a fixed original label + concrete visual details (hair, eyes, markings, armor/body materials, exact palette, build, rim lighting) and **always repeat the fixed label** instead of pronouns ("he", "she", "the other") so characters stay locked in fast action.
  - Example: `Blue-Striped Youth (short pink hair, dark blue geometric markings across face and arms, matte dark cropped vest, loose white trousers, crisp cyan rim lighting)` instead of `Akaza`.
  - Example: `Starfield Warrior (tall lean build, dark silhouette covered in glowing galaxies and starlight patterns, sharp glowing eyes)` instead of `Cosmic Garou`.
- Describe the visual style by **theatrical movie-budget craft traits** (`ten-billion-dollar theatrical 2D sakuga anime animation, razor-sharp fine black ink linework, vibrant electric high-contrast color explosions, blinding black-and-white and neon impact frames, smear frames, dramatic rim lighting and cinematic compositing`), never by naming an existing anime or studio, and **NEVER** downgrade to `"TV anime"`, `"flat cel shading"`, or `"two-tone shadows"`.

### 2. Rewrite All Named Moves as Literal Visual Physics
- Strip every named technique, jutsu, or weapon (Rasengan, Susanoo, Kamehameha, Shadow Clones, Gear 5, Hollow Purple, Bankai, Domain Expansion, Spacial Rend, Psycho Boost, etc.).
- Describe only what visibly happens on screen:
  - **Energy orb** -> `a compressed, rapidly spinning translucent blue-white wind sphere glowing in an upturned palm`
  - **Clones** -> `fingers crossed at chest, burst of thick white smoke, six identical copies fanning out; struck copies vanish cleanly into smoke`
  - **Giant energy avatar** -> `a towering translucent violet ribbed energy armor manifesting behind the fighter`
  - **Spatial slash** -> `claws swinging in a blinding magenta crescent that fractures space itself like shattered glass, bending starlight and snapping an incoming attack backward through curved space`
  - **Beam clash** -> `both palms drawn to the waist, then unleashing a thick blinding blue-white plasma beam tearing up dust and stone`
  - **Dual vortex merge** -> `a blue vortex and red vortex colliding into a single blinding dark-purple sphere that erases everything in its path`

### 3. Avoid Hidden Safety-Filter Triggers & Negative-Prompt Spam
- Audit every action line for wording a classifier could misread as strangling, choking, self-harm, or graphic injury (e.g., `"the tie pulled tight at his collar"` triggered 6 consecutive blocks on an original character until changed to `"the tie held in his fist"`). Avoid neck/throat grabs, tight collars, blood, gore, and impaling.
- Keep negative prompts minimal (**0–1 phrase max**, e.g. `No on-screen text.`). Stuffing long lists of negative words (`no blood, no gore, no violence...`) can trip the safety filter by putting flagged tokens into the prompt.

### 4. Reference Image & Clip-Length Rules
- Kling 4.5 is extremely image-hungry: **the first frame sets the style ceiling for the entire 45 seconds.**
- Never upload official anime screenshots, manga panels, logos/watermarks, or multi-angle character turnaround sheets.
- Make a poster-grade 16:9 first frame (`nano_banana_3`) with a 5-layer layout: theatrical 2D anime style spec, landmark-rich stage/weather/horizon, diagonal two-subject extreme perspective, compressed gap between fighters, and strictly separated palettes. Zero split-screen, zero letterbox bars, zero borders.
- Always open line 1 of the video prompt with the **hard sole-reference lock**:
  `Strictly use <<<image_1>>> as the exact first frame and the ONLY reference for character designs, proportions, colors, ink linework, cel shading, lighting, and scene.`
- For two-character fights, either:
  1. Use that freshly generated 16:9 face-off/clash frame (`<<<image_1>>>`) where neither face is an exact canon screenshot, OR
  2. Put **only one fighter** in the opening first frame and generate the second fighter purely from text description (fallback if 2-fighter image trips moderation).
- If a reference image still trips moderation, swap to a less iconic angle or tighter dynamic action crop (side profile, over-the-shoulder, three-quarter/back shot, or partial face framing).
- Test risky concepts at **5s / 480p** first before committing to longer or 1080p generations; shorter 5s clips can pass when 10s+ clips trip moderation.

### 5. Two-Pass Retry Workflow
- **Pass 1:** Strip all character/series/IP names, assign fixed labels + exact reference-locked colors/materials/rim lighting, rewrite named moves into literal physics, keep negative prompts to 0–1 phrase, and audit for neck/throat/injury wording.
- **Pass 2 (if rejected):** Soften overly close canon design features, rewrite every combat beat/aura as pure physical visuals, swap to a newly generated less-obvious first frame (or 1-fighter frame), and retry at 5s / 480p.

---

## Viral 45s Blueprint — Arvin 32-Shot / 5-Act Physical Sakuga Standard (MANDATORY)

Never write a 45-second fight as 5–6 long 7–9s "phases" packed with hype adjectives ("titanic", "colossal", "nuclear") — Kling 4.5 averages long phases into slow floating beam-staring. Instead, follow the exact viral X blueprint (@Arvin010717 / @simtaxomax / @NyxNovaVA / @BaoDou3772):

### 1. Opening Lock Block (First 4 Short Blocks)
1. **Sole-reference first line:** `Strictly use <<<image_1>>> as the exact first frame and the ONLY reference for character designs, body proportions, exact colors, ink linework, shading, lighting, and scene. Create a 45-second, 30-to-32-shot big-budget Japanese theatrical 2D hand-drawn sakuga anime battle.`
2. **Global Style & Craft Lock:** `100% inherit <<<image_1>>>'s hand-drawn theatrical 2D anime look, razor-sharp ink linework, crisp rim lighting, vibrant high-contrast color explosions, smear frames, extreme foreshortening, on-threes wind-ups shifting to on-twos normal action and on-ones 24fps at peak impact, and 4-frame B/W + neon impact bursts.`
3. **Fighters & Strict Color Separation:** Define Fighter A and Fighter B with fixed visual labels, exact locked colors from `<<<image_1>>>`, and **strictly separated energy palettes** that never bleed into each other (repeat each fighter's energy color in every shot).
4. **Landmark-Rich Arena (NEVER Empty Void):** Always give the camera parallax and scale — e.g. low orbit over a planet's curved blue-white horizon, dense drifting meteor belt, shattered rock columns, clouds/moon, or fractured dimensional glass shards. Empty black space hides speed and causes filler shots.

### 2. Five Acts, 30–32 Numbered Micro-Shots (1.0–1.5s Each)
- **Act 1 (Shots 1–6, 0.0–8.5s): Immediate Mid-Hit Opening & Close-Quarters Brawl.** Start mid-action at `0.0s` — never standing around. Immediate clash, melee slam, counter-grab/deflection, and first smash through scenery.
- **Act 2 (Shots 7–13, 8.5–18.0s): Relentless Physical Escalation & Signature Power Tricks.** Use each fighter's unique powers *physically* (warping/slicing space like shattered glass, curving an incoming attack back, instant distance-compression teleport, tentacle whips, regrowing severed limbs, surfing along an energy beam on a blade, smashing foes through meteors).
- **Act 3 (Shots 14–19, 18.0–27.0s): Mid-Combo Form Shift / Power Unlock + 1st Breathing/Slow-Mo Contrast.** Insert one brief **0.2x slow-motion beat** (e.g. shattered debris/sparks suspended mid-air) right before a brutal form-shift counterattack so speed actually registers.
- **Act 4 (Shots 20–26, 27.0–37.5s): Full-Arsenal Destruction & Pre-Climax Silence.** Maximum kinetic exchanges tearing through the arena, culminating in both fighters charging their signature finishers, a **0.3-second complete audio-cut negative-color silence frame**, and a **4-frame pencil-draft / B&W / neon impact explosion**.
- **Act 5 (Shots 27–32, 37.5–45.0s): Climax Collision, Decisive Finish & Held Poster Frame.** One earned beam/finisher payoff, shockwave clearing the arena, decisive physical/energy finish, and a **1.0–1.5s held theatrical aftermath frame** (`43.5–45.0s`) with drifting embers/debris before hard cut.

### 3. The Mechanical Action Chain Inside Every 1.0–1.5s Shot
Each numbered shot holds **ONE complete physical action chain** — zero empty hype adjectives ("titanic", "colossal", "godlike", "nuclear"). Every shot specifies:
1. **Timestamp + Camera Angle** (`Shot 4 (4.2–5.6s | Extreme low-angle whip-pan tracking)` — new angle every cut, cutting mid-motion)
2. **Wind-Up & Trajectory** (exact limb/body motion + opponent's simultaneous counter-action — never turn-based)
3. **Contact & Body Deformation** (squash/stretch, body folding around the blow, through-body shockwave ring)
4. **2–3 Frame Freeze + Impact Frames** (on heavy hits: B/W ink flash or inverted neon impact frames + smear frames)
5. **Knockback Physics & Scenery Destruction** (target blasted through a meteor/rock/rift with flying shards, then inertia braking or immediate counter)

### 4. Physical-First Rule (Anti-Beam-Spam)
- **At least 70–80% of the 30–32 shots must be close-quarters physical combat, terrain slams, grapples, dodges, spatial/psychic tricks, and environmental destruction.**
- Never turn more than 1–2 shots into beam clashes — save the signature beam/finisher for ONE earned climax payoff (or make a fighter physically interact with a beam, e.g. slicing it, bending it through curved space, or surfing up it).

### 5. Reference-Accurate Form Changes (NEVER Change Locked Colors)
- When a character shifts forms mid-fight, **NEVER invent new body colors** that contradict `<<<image_1>>>` (e.g. never call a coral-red/teal creature "dark-grey" or "yellowish-white" from shadow misreads).
- Describe every form shift by **silhouette, limb shape, armor bulk, and transformation flash ONLY**, explicitly stating `keeping the exact reference-accurate colors and ink style of <<<image_1>>>`:
  - Example: `flashes in electric teal light and morphs its silhouette while keeping its exact coral-red and teal colors from <<<image_1>>> — torso swelling into thick curved dome plates (shield stance) / streamlining into a sleek swept-back crest and thin whip-like trailing ribbons (high-speed stance) / splitting its ribbons into four razor-sharp whip blades (all-out attack stance)`.
- For multi-segment workflows (>45s or hard form swaps), lock start+end keyframes with `nano_banana_3` per form and stitch segments.

### 6. Dedicated Diegetic Audio & Clean-Frame Block
- End every prompt with a concrete **Audio** block referencing specific shot timestamps: diegetic SFX only (bone-crunching impacts, glass-like spatial shatters, psychic hums, rock/meteor explosions, wind shear, **chime-like slow-mo debris beat in Act 3**, **0.3s total vacuum silence right before the Act 4 climax impact frames**, followed by sub-bass detonation and quiet drifting-debris aftermath). **No BGM, no voiceover/dialogue.**
- Minimal clean-frame negative line: `No on-screen text, no UI, no watermarks, no split-screen borders.`

### 7. Direct Higgsfield Workflow (Draft First, Upscale Winners)
1. Pass the 16:9 poster-grade first frame as `<<<image_1>>>` via `image_references` (never combine `image_references` with `start_image`/`end_image`).
2. Always generate at `resolution: "480p"`, `draft: true`, `prompt_mode: "director"` first to verify moderation pass, form accuracy, and shot-by-shot choreography cheaply.
3. Inspect a contact sheet (or `videoReview`) to verify zero knockoff designs and zero empty-void beam spam before upscaling winners to `1080p` via `draft_job_id` (and re-check 1080p for prop/color drift).

---

## Reference Prompt 1 — V1 Core IP-Scrubbing Ruleset (Baseline)

```text
KLING 4.5 PREVIEW ANIME PROMPTING RULES (MODERATION-SAFE)

Context: Kling 4.5 Preview enforces a strict IP/copyright filter on recognizable anime characters, series, and named abilities, which often surfaces as a generic "NSFW" or "Restricted content detected" rejection and refunds credits. Follow these rules on every prompt and reference image.

1. ZERO IP, CHARACTER, OR SERIES NAMES
- Never include any copyrighted anime character name, series title, studio name, faction, or signature location in the prompt, title, or metadata.
- Replace every character with a short original label + concrete visual appearance (hair style/color, eyes, facial markings, outfit colors/layers, build, accessories).
- Example: instead of "Akaza" -> "Blue-Striped Youth (short pink hair, dark blue geometric markings across face and arms, sleeveless cropped dark vest, white baggy trousers, barefoot)".
- Example: instead of "Cosmic Garou" -> "Starfield Warrior (tall lean build, dark silhouette covered in glowing galaxies and starlight patterns, sharp glowing eyes)".
- Reference the animation aesthetic by theatrical visual traits (e.g., "ten-billion-dollar theatrical 2D sakuga anime animation, razor-sharp fine black ink linework, dynamic impact frames, smear frames, dramatic rim lighting"), never by naming an existing show or studio.

2. REWRITE NAMED ATTACKS AS LITERAL VISUAL PHYSICS
- Never use named moves, jutsu, techniques, or copyrighted weapon names (e.g., Rasengan, Susanoo, Kamehameha, Bankai, Domain Expansion).
- Describe what actually appears on screen using pure physical and visual language:
  - Energy spheres -> "a compressed, rapidly spinning sphere of glowing blue-white wind and chakra-like sparks held in his palm"
  - Giant spectral armor -> "a towering translucent violet energy avatar of ribbed spectral armor towering behind him"
  - Beam attacks -> "a blinding cyan plasma beam erupting forward from both palms, tearing up dust and rock"
- Keep camera movement, shot pacing, lighting, impact frames, and choreography detailed and cinematic.

3. REFERENCE IMAGE RULES
- Do NOT upload official anime screenshots, manga panels, logos, watermarks, or standard multi-angle character turnaround sheets.
- Use a freshly generated stylized first frame in the desired anime aesthetic, clean of text/watermarks, and avoid overly iconic front-facing canon portraits when possible.
- If a reference image still trips moderation, try a less iconic angle or a tighter dynamic action crop (e.g., side profile, over-the-shoulder, back/three-quarter shot, or partial face framing).

4. TWO-PASS FALLBACK WORKFLOW
- Pass 1: Strip all character, series, and IP names; substitute original labels + visual descriptions; keep choreography and camera work.
- Pass 2 (if Pass 1 is rejected): Rewrite every ability, aura, weapon, and combat beat as pure literal visuals, soften any close visual resemblance that mirrors a famous canon design too closely, and swap to a newly generated, less obvious first frame.
```

---

## Reference Prompt 2 — V2 Condensed Prompting Ruleset (Higgsfield-Ready)

```text
KLING 4.5 PREVIEW ANIME PROMPTING RULES (V2 — MODERATION-SAFE)

Why prompts get rejected:
Kling 4.5 Preview runs both a strict IP/copyright classifier (on recognizable anime characters, series, and named attacks) and a sensitive safety classifier (on physical phrasing and negative-prompt keywords). On wrappers like Higgsfield, both often surface as a generic "NSFW" or "Restricted content detected" error and refund credits. Follow these rules on every prompt and reference image.

1. ZERO IP, CHARACTER, OR SERIES NAMES
- Never include copyrighted character names, anime titles, studios, factions, or signature locations anywhere in the prompt or metadata.
- Assign each character a fixed original label + concrete visual details (hair, eyes, markings, clothing materials/colors, build, rim lighting) and ALWAYS repeat the fixed label instead of pronouns ("he", "she", "the other") so characters stay locked in fast action.
  - Example: "Blue-Striped Youth (short pink hair, dark blue geometric markings across face and arms, matte dark cropped vest, loose white trousers, crisp cyan rim lighting)" instead of "Akaza".
- Describe the visual style by theatrical movie-budget craft traits ("ten-billion-dollar theatrical 2D sakuga anime animation, razor-sharp ink linework, vibrant electric high-contrast color explosions, blinding impact frames, smear frames, heavy rim light"), never by naming an existing anime or studio.

2. REWRITE ALL NAMED MOVES AS LITERAL VISUAL PHYSICS
- Strip every named technique, jutsu, or weapon (Rasengan, Susanoo, Kamehameha, Shadow Clones, Gear 5, Hollow Purple, Bankai, etc.).
- Describe only what visibly happens on screen:
  - Energy orb -> "a compressed, rapidly spinning translucent blue-white wind sphere glowing in an upturned palm"
  - Clones -> "fingers crossed at chest, burst of thick white smoke, six identical copies fanning out; struck copies vanish cleanly into smoke"
  - Giant energy avatar -> "a towering translucent violet ribbed energy armor manifesting behind the fighter"
  - Beam clash -> "both palms drawn to the waist, then unleashing a thick blinding blue-white plasma beam tearing up dust and stone"

3. AVOID HIDDEN SAFETY-FILTER TRIGGERS & NEGATIVE-PROMPT SPAM
- Audit every action line for wording a classifier could misread as strangling, choking, self-harm, or graphic injury (e.g., "tie pulled tight at his collar" triggered 6 rejections in a row until changed to "tie held in his fist"; avoid neck/throat grabs, tight collars, blood, gore, impaling).
- Keep negative prompts minimal (0–1 phrase max). Stuffing long lists of negative words ("no blood, no gore, no violence...") can trip the safety filter by putting flagged tokens into the prompt.

4. REFERENCE IMAGE & CLIP-LENGTH RULES
- Never upload official anime screenshots, manga panels, logos/watermarks, or multi-angle character turnaround sheets.
- Use a freshly generated stylized first frame (clean of logos/text) rather than an iconic canon portrait.
- For two-character fights, either (a) put ONLY ONE fighter in the opening first frame and generate the second fighter purely from text description, or (b) use a freshly generated 16:9 face-off frame where neither face is an exact canon screenshot.
- Test risky concepts at 5s (and lower res if available) first before committing to longer/higher-res generations; shorter 5s clips can pass when 10s+ clips trip moderation.

5. TWO-PASS RETRY WORKFLOW
- Pass 1: Strip all character/series/IP names, use fixed labels + clothing materials/rim lighting, keep negative prompts to 0–1 phrase, and audit for neck/throat/injury wording.
- Pass 2 (if rejected): Rewrite every ability/aura as pure physical visuals, soften overly close canon features, swap to a newly generated less-obvious first frame (or 1-fighter frame), and retry at 5s.
```
