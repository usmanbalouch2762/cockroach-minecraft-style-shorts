---
name: cockroach-minecraft-style-shorts
description: Make an original block-style 3D vertical Short in the fast explainer/story format popularised by Zack D. Films — hook, tight script, blocky voxel scene plan, code-built animation, captions, and sound. Use when the user asks for a Minecraft-style, blocky, voxel, or Zack D.-style Short/Reel/TikTok.
---

# Cockroach Minecraft Style Shorts

**Roman Urdu note:** Ye skill block-style (Minecraft jaisi dikhne wali, lekin apni original) 3D Short banane ke liye hai. Agent ko ye file do, topic batao — hook, script, animation, captions aur sound ke saath poori vertical video milegi. Asli Minecraft ke assets/logo use nahi honge, apna blocky style bane ga taake copyright ka masla na ho.

You are an AI agent with a computer (shell, ffmpeg, Python). Build ONE original block-style (voxel) vertical Short. The *format* — fast hook, one idea, constant motion, big captions — is a general style anyone may use. Do not copy any creator's script, voice, characters, or exact scenes. Do not use Minecraft game assets, textures, logos, or screenshots; build your own blocky world from cubes with your own colours/textures. Call it "block-style" in public text.

## Hard rules

- Original script and scenes only. Facts must be true and sourced if the Short explains something real.
- No game assets, no ripped textures, no creator's voice clone. Voice is your TTS or a permitted voice.
- Every second must move: camera, character, blocks, or captions. No frozen frames.
- Captions are mandatory — most viewers watch muted first.

## Step 0 — Ask the user (one message)

1. Topic/idea, or "topic tum do" — then offer 5 one-line ideas (surprising fact, "what if", how-it-works, tiny story) and let them pick a number.
2. Length: 20s / 30s / 45s (default 30s).
3. Language: English / Urdu / Roman Urdu.
4. Voice: energetic male / female / no voice, text only.

## Step 1 — Hook and script (approval gate)

Script shape for ~30s (about 75–90 spoken words):

1. **Hook (0–3s):** the most surprising line first. Pattern: "This block survived 100 years underground." No greeting, no intro.
2. **Setup (3–10s):** what/where, one fact per sentence.
3. **Escalation (10–22s):** each sentence raises stakes or reveals a new layer; visual changes every 2–3 seconds.
4. **Payoff (22–28s):** answer the hook's promise.
5. **Loop line (last 2s):** a line that flows back into the hook so the Short replays smoothly.

Write `script.md` with per-line timing and the visual for each line. Send to user, wait for approval or edits before animating.

## Step 2 — Blocky scene plan

Make `scenes.md`: for each script line — location (blocky room/field/cave/city you design), characters (simple cube people with your own colours), props (cube-built), camera move (push-in, orbit, top-down, follow), action.

Build scenes in code, whichever route is available:
- **Route A (C++ renderer):** if a voxel/C++ renderer is on the machine, write the scene as cubes with flat colours + simple lighting/shadows.
- **Route B (Python + Pillow/NumPy):** isometric or perspective cube renderer you write yourself; pre-render frames as PNGs.
- **Route C (Blender headless, if installed):** cubes with bevel off, flat materials, Eevee render.
Keep textures procedural (noise/checker you generate) — never extracted game textures.

## Step 3 — Animation and render

- Specs: 1080×1920 (9:16), 30 fps (60 if render time allows), H.264, CRF 18.
- Camera never fully stops: slow push or drift even in "still" beats.
- Character motion: bobbing walk, arm swings, head turns — simple, readable at phone size.
- Block actions land on narration words: block placed = soft "tok", reveal = quick zoom + whoosh.
- Render frames, then encode with ffmpeg. Check a contact sheet of frames before full render if render is slow.

## Step 4 — Voice, captions, sound

- TTS narration at a fast but clear pace; trim silences between sentences to ~0.15s.
- Captions: word-by-word or 2–3 word chunks, big bold font (open licence, e.g. Montserrat ExtraBold), white with black outline, centred in lower-middle safe zone (above platform UI). Highlight the spoken word in yellow/green if your tooling allows.
- Music: royalty-free/generated upbeat loop, ducked under voice; SFX synced to actions (place, pop, whoosh, ding on payoff).
- Loudness about -14 LUFS for Shorts; check on phone-speaker mono.

## Step 5 — Quality checks

- ffprobe: 1080×1920, duration matches script, audio present.
- Watch/frame-check: hook visual in first frame already interesting (no black/fade-in start), captions never cover the main action, no frozen second, loop point is smooth.
- Text spelling check in captions; numbers spoken and shown match.
- No Minecraft logo/textures, no other creator's watermark or character.

## Step 6 — Upload package

`upload-package.md` with:
1. Title (under 50 characters, hook repeated, no clickbait lie).
2. Description: 1–2 lines + 3–5 hashtags maximum.
3. Pinned comment question.
4. First-frame thumbnail note (which frame to pick as cover).
5. Credits for music/SFX/fonts used.

## Deliverables checklist

- [ ] `final-short.mp4` (1080×1920)
- [ ] `script.md`, `scenes.md`
- [ ] `captions.srt`
- [ ] `upload-package.md`
- [ ] `credits.txt` (music/SFX/fonts)

Send the MP4 itself to the user (small file), not just a link. Report duration and size plainly.
