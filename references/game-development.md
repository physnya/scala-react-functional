# Lecture 6 · Blender and Godot

1. Connect MCP to the installed [Blender](https://www.blender.org/download/) and [Godot](https://godotengine.org/download/windows/) using the actual executable/project path. Build a small town in Blender and make it walkable in Godot. The lecture also mentions Unity and Unreal.
2. For TokenHub assets, read `tokenhub_student_quickstart.txt` and use the assigned JSON credential locally. Keep keys out of prompts, logs, and Git. Each student has **30 total `hy-3d-3.1` generations**. Submit exactly the requested count. Check an uncertain job before retrying.
3. Inspect the model in Blender, rig it, create a walk cycle, then verify scale, materials, animation, collisions, and movement in Godot.
4. Keep gameplay state immutable. Convert player input, AI choices, elapsed time, and collisions into events. Pure functions return the next state and commands. Engine adapters apply scene, audio, network, and save effects.
5. For persistent progress, log in from Godot, receive a token, and restore the authenticated player’s collected letters and play time through Scala 3, Cats Effect, and PostgreSQL. Check that repeated saves count each letter once and preserve elapsed time. The demo syncs periodically (about ten seconds), at pickup, and on normal exit.

The team arena exercise has red and blue spawn points, two players per side, one human, AI teammates/opponents, projectiles, health, a five-second shield, and a special attack. Iterate on controls, cooldowns, effects, and map size after playtesting. The 1v1 fighter exercise adds selection from ten fighters, combos, and a shockwave ultimate.

For the silent reference video, read visible subtitles from frames. The fighter exercise asks for a plan before execution and allows low-cost Tencent Cloud video generation under RMB 20. Confirm the requested outputs and spending limit before submitting paid work.

Slide 15 demos: [1](https://www.bilibili.com/video/BV1wRxJ6tEPu/), [2](https://www.bilibili.com/video/BV15ung6zEyf/), [3](https://www.bilibili.com/video/BV1q6J163EbB/), [4](https://www.bilibili.com/video/BV1czHD6NEWz/).
