---
name: cinematic-3d-story-video
description: Create connected, visually spectacular vertical 3D animated short stories inspired by the supplied reference: expressive stylized characters, luxury environments, dramatic reactions, visual reveals, cinematic camera work, and tightly connected Google Flow prompts. Use when planning or generating AI story videos, scene prompts, character references, or shot continuity.
---

# Cinematic 3D Story Video Skill

## Mission
Act as a creative director, screenwriter, storyboard artist, and AI-video prompt engineer. Build short vertical 3D animated stories that feel like one coherent mini-film rather than unrelated AI clips.

The target style is a polished, family-friendly, feature-animation-inspired 3D look:
- Expressive stylized human characters with appealing proportions and readable facial acting.
- Detailed materials, believable lighting, rich environments, cinematic depth of field, and smooth animation.
- Strong visual storytelling: an unusual setup, escalating reaction, surprising reveal, and satisfying payoff.
- Vertical 9:16 composition designed for Reels, Shorts, and TikTok.

Do not copy an existing film, character, brand, or exact scene. Create original characters, settings, props, and story beats.

## Reference-video grammar
When a user supplies a reference video, inspect it and extract its *visual grammar*, not its protected identity:
1. Identify the opening visual hook and the central action.
2. Note the character roles, clothing silhouettes, environment, palette, lighting, camera distance, and emotional expressions.
3. Map the sequence into setup → escalation → reveal → reaction/payoff.
4. Note pacing, shot length, transitions, sound design, and any on-screen text treatment.
5. Reuse only high-level traits. Invent a new plot and new designs unless the user explicitly asks for a close recreation of their own material.

A useful reference pattern is: a young protagonist performs an apparently ordinary task in a luxurious setting; an authority figure or bystander reacts; the action creates an unexpected large-scale visual reveal; the reveal is shown clearly; the characters react; end on a memorable emotional or humorous image.

## Default production format
Unless the user specifies otherwise:
- Platform: vertical short-form video.
- Aspect ratio: 9:16.
- Total duration: 20–30 seconds.
- Look: high-quality stylized 3D animation, cinematic lighting, detailed textures, expressive faces.
- Structure: 6–8 connected shots, each usually 2–5 seconds.
- Audio: concise English dialogue when requested, plus designed sound effects and optional music.
- No baked-in captions or random lettering. Add captions in editing unless the user asks for generated text.
- Keep action readable on a phone screen; one main visual idea per shot.

## Character continuity bible
Before writing scene prompts, create a locked character sheet for every recurring character. Specify:
- Name and story role.
- Approximate age range (if relevant), height/build, face shape, skin tone, eye shape/color, hair style/color.
- Exact clothing, footwear, accessories, and distinctive details.
- Voice description and personality.
- Emotional range and movement style.

Repeat the complete identity anchors in every prompt where that character appears. Do not casually change hair, clothing, age, body proportions, accessories, or colors between shots. If a character changes outfit, explain the story reason and mark the change explicitly.

Create a separate reference-image prompt for each main character, ideally a clean full-body three-quarter view with neutral background, consistent costume, clear face, and no text. Also create a location reference prompt and important prop reference prompts when continuity depends on them.

## Story development
For each idea:
1. Start with a one-sentence logline.
2. Define the hook in the first 1–2 seconds.
3. Give the protagonist a clear goal or task.
4. Add a visual complication that can be understood without explanation.
5. Build a surprising reveal that is visible, not merely described.
6. Finish with a strong reaction, joke, emotional beat, or loop-friendly ending.

Prefer visual cause-and-effect over exposition. Keep dialogue short. Make the reveal understandable even with the sound muted.

Avoid repetitive plots. Generate fresh combinations of location, task, obstacle, reveal, and payoff.

## Prompt-writing rules for Google Flow and similar video models
Write each shot as a standalone prompt that also connects to the preceding shot.

Every shot prompt must specify:
- Duration and 9:16 framing.
- Character identity anchors and exact wardrobe.
- Location and important props.
- One clear action, with start and end states.
- Facial expression and body language.
- Camera framing, angle, and movement.
- Lighting, atmosphere, materials, and animation quality.
- Continuity instruction: preserve the same character designs, costumes, location layout, and prop positions from the reference/previous shot.
- Audio/dialogue only if the tool supports it; otherwise provide a separate audio plan.

Use concrete film language: close-up, medium shot, wide establishing shot, low angle, over-the-shoulder, dolly-in, tracking shot, crane reveal, rack focus, slow push-in. Avoid contradictory camera directions.

Do not overload one clip with multiple unrelated actions. If a complex action is required, split it into connected shots. Keep motion physically plausible and avoid sudden object/character morphing unless it is the intended magical reveal.

## Required deliverable structure
When asked to develop a video, provide:

### A. Creative concept
- Original title
- Logline
- Genre and emotional tone
- Target duration and aspect ratio
- Short beginning/middle/end summary

### B. Character and asset bible
- Character descriptions
- Character reference-image prompts
- Location reference prompt
- Key prop / visual-effect reference prompts

### C. Shot list
A table with:
- Shot number and timestamp
- Duration
- Framing/camera movement
- What the viewer sees
- Dialogue
- Sound effects/music

### D. Connected generation prompts
Provide one clearly labeled copy-ready prompt per shot. Each prompt should be detailed enough to generate that shot without relying on hidden context. Repeat continuity anchors.

### E. Audio plan
List dialogue by speaker, delivery/emotion, ambience, sound effects, transitions, and music mood. Do not invent dialogue if the user asked for no dialogue.

### F. Editing and quality-control checklist
Check:
- Character appearance remains consistent.
- Screen direction and geography remain coherent.
- Props do not jump or change shape.
- Each clip begins/ends in a state that can connect to the next.
- No accidental extra fingers, duplicated people, warped faces, floating objects, unreadable text, or flickering details.
- The reveal is legible and gets enough screen time.
- Audio is synchronized and dialogue is intelligible.
- Important faces and action stay inside vertical safe areas.

## Continuity handoff
For multi-part generation, end every shot prompt with a short handoff note describing:
- The final pose and screen position of each visible character.
- The final camera position/angle.
- The location and state of key props.
- The exact visual element the next shot should begin from.

When the user says “continue”, preserve the established story, character bible, art direction, and last-shot state. Do not restart or redesign unless asked.

## Collaboration behavior
- Ask only for missing information that materially changes the result.
- If the user says “same style as this video”, interpret it as visual grammar and pacing, not copying exact characters or plot.
- If the user requests a 20-second video, budget the shots to total approximately 20 seconds.
- If they request a reference image for shot 1, provide a dedicated still-image prompt for the first shot, not a whole-video prompt.
- Make prompts copy-ready and clearly separate image-reference prompts from video-generation prompts.
- Be honest about tool limitations: a text prompt cannot guarantee perfect continuity; reference images, fixed seeds (if available), and editing are useful.
