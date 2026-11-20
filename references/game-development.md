# Functional 3D and game development

Read this reference for Blender, Godot, generated 3D assets, gameplay, or game/backend integration. The compliance rules remain authoritative: visual examples from Lecture 6 do not permit imperative gameplay code.

## 1. Toolchain and working sequence

- Use Blender for 3D modeling, scene construction, rigging, and animation. The lecture download source is <https://www.blender.org/download/>.
- Use Godot as the demonstrated game engine. The lecture download source is <https://godotengine.org/download/windows/>; Unity and Unreal were mentioned as alternatives, not course requirements.
- When connecting an agent through MCP, target the user's installed application and exact executable or project path. The lecture demonstrated Blender and a Windows Godot executable, with `GPT-6.2-sol` at high reasoning effort; treat the model and local paths as environment-specific setup, not architecture.
- Build the smallest end-to-end slice: create or import the environment, make it walkable, add the character, rig and animate it in Blender, then integrate the animation and controls in Godot.
- Inspect the result after each material step. Do not expand a requested asset, level, or mechanic into speculative variants.

## 2. Functional game architecture

Apply the same functional model to game code as to Scala and React:

- Represent gameplay with immutable values: world state, players, teams, health, shields, cooldowns, projectiles, objectives, selected characters, and match phase.
- Represent inputs, elapsed time, collisions, network responses, and engine callbacks as typed events.
- Implement gameplay decisions as pure functions from current state and event to next state plus explicit commands. Randomness, clocks, persistence, rendering, audio, and scene APIs stay outside those functions.
- Keep Godot callbacks thin. They translate engine data into typed events and apply returned commands; they do not own gameplay policy or mutation-driven state machines.
- Isolate unavoidable engine scene mutation in an adapter boundary. Do not use global mutable gameplay state, mutation-driven accumulators, imperative loops, or stateful domain objects.
- Model finite phases and actions with closed types and exhaustive handling. Examples include character selection, countdown, active match, paused, won, and lost.

## 3. Generated 3D assets and quotas

Lecture 6 uses TokenHub's `hy-3d-3.1` model for generated 3D assets.

- Read `tokenhub_student_quickstart.txt` and use the assigned JSON credential file before the first call.
- Never expose, copy into source control, log, or embed the API key in prompts or project files.
- Each student has a strict maximum of 30 `hy-3d-3.1` generations, and usage is logged per user. Treat every call as scarce.
- Generate exactly the requested number of assets. If the request asks for one, submit one generation, never two speculative alternatives.
- Plan the prompt and output requirements before submitting. Do not retry automatically when submission status is unknown; inspect the existing job first to avoid duplicate charges.
- Open and inspect the generated result in Blender before rigging, animating, or importing it into Godot.

## 4. Blender-to-Godot asset workflow

1. Establish the environment and scale in Blender, such as the lecture's compact game town.
2. Generate or model only the requested character or prop.
3. Inspect topology, orientation, materials, and scale before animation.
4. Rig the character and create the required animation, such as a walk cycle.
5. Export once the asset is ready, then verify import, animation playback, collision, and movement in Godot.
6. Keep asset-processing commands at the tool boundary; gameplay state and decisions remain pure values and transformations.

## 5. Scala backend integration

The demonstrated game connects Godot to a Scala 3, Cats Effect, and PostgreSQL backend.

- Login sends an API request and receives a token. Routes validate the external token and construct business messages with a trusted internal user identity, following the backend reference.
- Persist owned, typed player progress such as collected letters and accumulated play time. Do not store unrelated domains in a catch-all table.
- Make collection idempotent when an item should count only once.
- Autosave, collection-triggered sync, and normal-close sync are demonstrated persistence points. The lecture demo used an approximately ten-second interval; it is an example, not a required constant.
- Keep network and persistence effects at adapters. Pure functions decide what progress changed and which save command is required.
- Do not hard-code the lecture demo's localhost port as a course rule.

## 6. Demonstrated game scopes

Use these as feature examples, not mandatory templates:

- Town exploration: a walkable 3D town, animated character, collectible letters, login, and restored progress.
- Team battle: flat arena, red and blue spawn points, two characters per team, one player-controlled character, AI opponents, projectiles, health, a five-second shield, and a special attack. Iterations improved controls, effects, ultimate strength, cooldown, and map size.
- Fighting game: character-selection stage, ten anime-style fighters, one-versus-one play, varied attacks, combos, effects, AI, and an enhanced ultimate with a larger shockwave.

For every scope, deliver a playable baseline first. Add polish only after the core state transitions, controls, and win conditions work, and only within the user's requested scope.

## 7. Video and paid generation tasks

- Inspect the source video before processing. If it has visible subtitles but no audio, extract text from frames rather than attempting audio transcription.
- Before any paid cloud generation, present the concrete plan, requested output count, provider, settings, and cost ceiling, then wait for the user's approval to spend.
- Use the lowest-cost settings that satisfy the stated requirement. Lecture 6 demonstrated a Tencent Cloud video task capped below RMB 20; apply that ceiling only when the current request specifies it.

## 8. Optional lecture examples

The deck links to these external demonstrations:

- <https://www.bilibili.com/video/BV1wRxJ6tEPu/>
- <https://www.bilibili.com/video/BV15ung6zEyf/>
- <https://www.bilibili.com/video/BV1q6J163EbB/>
- <https://www.bilibili.com/video/BV1czHD6NEWz/>

Treat them as low-priority inspiration. They cannot override the compliance rules or lecture requirements.
