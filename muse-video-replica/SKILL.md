# Muse Video Replica

Use this when the user gives a reference short video and wants Meta Muse Video to recreate the same one — same framing, same moves, same beat — not just a video on the same theme. Also use it when a first attempt came out off and needs targeted rework instead of starting over.

Source idea: @Gavin118118's post (2026-12-21) introducing the open-source skill muse-video-replica by Jasper1277 (https://github.com/Jasper1277/muse-video-replica), itself organised from Eric @LiEvancool's article on recreating viral videos with Muse. This skill restates that workflow in general terms; it is not a copy of the repo text.

## When to use

- Single-person or few-person short videos around 10 seconds: close-up selfies, full-body dance, outfit-change / beat-sync clips, product demos.
- The user has the original file and can run ffmpeg locally.
- The goal is "recognisably the same video", not "a new video on the same topic".

## When not to use

- Long stretches of spoken Mandarin dialogue or acted dialogue — lip sync drifts; make a silent close-mouthed version and dub later instead.
- Complex multi-person group dance longer than 20 seconds — drift accumulates across segments; cut a 6–10 second highlight instead.
- Big mirror walls plus intricate close-up hand magic — reflections desync and fingers glitch.
- Commercial delivery that needs native 4K 60fps — Muse's native output is capped at 720p / 24fps (see "Check before use" below).

## Core idea

Do not hand the model a vague summary ("beautiful girl, cinematic feel") — it will fill in the gaps at random and the face, camera and hands will drift. Measure first, then write instructions a camera and a physics engine can execute: real seconds, real coordinates, real BPM. Every number in the prompt must come from a measurement; if it cannot be measured, leave that line out instead of inventing it.

## How to use

1. Ask for the reference video file (MP4). If it is only a link, pull it with yt-dlp from X / YouTube; a Douyin in-site link usually needs the MP4 saved by hand because of cookie checks.
2. Run the four steps below and deliver the prompt pack (see "What to deliver").
3. Generate, compare the result against the original at the same timestamps, and rework only the 1–2 sections that drifted (see "Rework").

## Steps

### 0. Judge whether it is worth recreating

Before touching ffmpeg, check three things:

- Does the original have hard subtitles, platform watermarks or stickers? If so, the first frame must be remade clean, or the model will paint the watermark into the whole video.
- Is there a long stretch of Mandarin speech? Switch to closed-mouth micro-expressions or silent lip movement and add audio in post.
- Is it over 20 seconds with many people? Split out a 6–10 second highlight instead of recreating the whole thing.

### 1. Measure the hard numbers with ffprobe / ffmpeg

Dependency: `ffmpeg` and `ffprobe` installed locally (Mac: `brew install ffmpeg`). This is the one hard dependency — without it the numbers are guesses.

```bash
# Real resolution, frame rate and exact duration
ffprobe -v error -select_streams v:0 \
  -show_entries stream=width,height,r_frame_rate \
  -show_entries format=duration -of default=nw=1 source.mp4

# Clean first frame (plain ASCII filename) + a 2fps 4x3 contact sheet
ffmpeg -y -v error -ss 0.0 -i source.mp4 -frames:v 1 first_frame_clean.png
ffmpeg -y -v error -i source.mp4 -vf "fps=2,scale=360:-1,tile=4x3" -frames:v 1 contact_sheet.jpg

# Separate 16k mono audio track, to check the real beat
ffmpeg -y -v error -i source.mp4 -vn -ac 1 -ar 16000 audio_16k.wav
```

Optional extras: find cut points with `select='gt(scene,0.35)'`, and overlay a 10% grid (`drawgrid=w=iw/10:h=ih/10`) on one frame per second to read coordinates.

What the numbers mean: a 1080×1920, 30fps, exactly 6.0-second original is above Muse's native 720p/24fps, so write the motion to the real seconds and judge sharpness against 720p. A beat is only a real beat when an audio energy peak lines up with a picture event — for example 120 BPM means one beat every 0.50 seconds, and two outfit changes landing on the strong beats at 2.00 and 4.00 seconds.

### 2. Read coordinates and real flaws

- **Lock framing with the 10% grid.** "Medium close-up" is not enough. On key frames read: top of head as a % of frame height, the eye line as a % range of frame height, left and right eye as % of frame width, shoulder line as % of frame height. Work out whether the camera moved or the person moved — for example, a head top at 2% of frame height leaning in, retreating to 20% as the person leans back, with the tripod untouched, means the framing change is the person's own movement. In the prompt, pin both coordinate sets, add "fixed camera throughout, no digital zoom", and name one anchor that never changes (e.g. a thin black strap always showing over the left shoulder). Start the framing section with "all left/right are from the viewer's perspective".
- **Read the real imaging flaws to kill the plastic look.** Look for sensor grain in the shadows, slight motion blur on fast hand moves, uneven blink intervals, and which side of the nose and jaw the shadow falls on. For head turns and looks at camera, write the order a real person moves in: eyeballs first, eyelids half a beat later, head follows, shoulders lift slightly, hair and clothing lag half a beat behind.
- **Check the first frame by eye.** Two common traps: stickers/watermarks stuck to the frame (remake a clean first frame in Muse Image or a similar tool before image-to-video), and a segment start frame that caught a half-blink — shifting 0.07 seconds earlier can turn a ruined frame into a clear one. Every segment's first frame needs a human look: eyes open, sharp, no watermark, no black screen.

### 3. Pick a prompt tier by shot type, then split if needed

Prompt length is not "longer is better" — it depends on the shot:

| Shot type | Tier | Length |
|---|---|---|
| One continuous take, close or extreme close-up, micro-expressions, phone front-camera selfie, 10 seconds or less | Micro-physiology tier | 1,200–3,500 words |
| Full-body dance, many hard cuts, outfit-change / product clips, or anything over 10 seconds split into segments | Strong-verb tier | 500–1,200 words per segment |

- Total ≤ 10.0 seconds: deliver as one segment.
- Total > 10.0 seconds: split at the original's cut points first, each segment ≤ 10.0 seconds; for a single long take, split evenly and start segment 2 from the previous segment's last generated frame.
- The "subject and outfit lock" paragraph must be reused word for word across segments.
- Every segment's first frame is checked by eye before upload.

**Micro-physiology tier (close-up):** lead with the uploaded reference image as frame 0, locking bone structure, makeup, hair, outfit, framing, exposure and background. Then: opening framing and camera (fixed mount or slight handheld breathing drift, no cuts, no digital zoom, coordinates), face/skin with 2–3 fixed anchors, scene/light/real flaws, a second-by-second micro-action timeline in the eyeballs → eyelids → head → hair order, sound layer, and a full negative list (no face swap, no drifting proportions, no plastic skin, no extra fingers, no lost anchor, no cuts, no zoom, no slow motion, no text/subtitles/watermarks/logos/borders).

**Strong-verb tier (dance / multi-shot):** same frame-0 lock, then subject lock, scene and light, camera and edit logic (one take, or a hard cut to close-up at an exact second; full-body shots must keep head and feet fully in frame), a beat timeline written with strong verbs (weight shifts, arm/hip/foot paths, eye line, the beat-drop turn or outfit change, then the physical settle of hair and clothing), sound with the measured BPM, and a negative list (no face swap, no extra fingers, no limb clipping, no sliding feet, no cropped head/feet, no teleporting props, no extra mirror double, no warped clothing, no slow motion, no text/watermarks/logos).

**Fill-in order:** seconds and aspect ratio first (wrong and the whole clip is wasted), then coordinates and fixed anchors, then scene/light/flaws, then the timeline split by real beats — never averaged — and keep the negative list whole, adding two or three item-specific lines.

**Translate praise words into executable instructions** — never put them in the prompt as-is:

| Vague praise | What to write instead |
|---|---|
| Cinematic / high-end feel | 35mm depth-of-field falloff, soft window light from one side, neutral slightly cool white balance, detail kept in the shadows with light sensor grain |
| Full of atmosphere / dreamy | Dusk blue-grey window light plus a 3200K warm bedside lamp, evening wind lifting two strands of hair at the cheek, bokeh light spots in the background |
| Beautiful / flawless face | Soft oval face, wide-set almond eyes with natural under-eye puff, shallow narrow double eyelids, straight narrow nose bridge, light coral-pink thin lips |
| Smooth / powerful movement | Real-time 1× speed, no slow motion, weight landing on the stride, a crisp stop into a 180° turn with hair flick, slight motion blur on fast moves |
| Ultra-real 8K / very realistic | Phone front-camera straight-out look, 720p light compression, visible pores on the nose, slight handheld breathing drift, no HDR sharpening |

For praise words not in the table, break them down the same way: where the light comes from, what colour temperature, what focal length, how shallow the depth of field, what flaws the skin and fabric keep, and how many times real speed the action runs at.

### 4. Dodge the five hard pitfalls

1. **Chinese characters in the reference image filename** — the upload fails with an upstream HTTP 400 before it even queues. Use a plain ASCII name like `v01_first_frame.png`, and always upload image first, text second.
2. **10-second hard cap per generation** — stuffing an 11- or 15-second original into one prompt makes the model fast-forward, swallow dance steps, or break the motion. Split as in step 3.
3. **Native sound, but the original song cannot be uploaded** — leave the sound layer out and the model invents mismatched music or odd noise; naming a song does not reproduce it. Always write the sound layer explicitly (for a quiet clip: room tone, breathing, no music). For a copyrighted Chinese hit, hold the moves with a pure beat at the same BPM and paste the original audio in an editor afterwards.
4. **Native quality cap 720p / 24fps** — demanding 4K 60fps wastes prompt weight on impossible quality words. Write motion to real seconds, judge against 720p/24fps, and upscale in post if more sharpness is needed.
5. **Fast moves with small bags and corner mirrors** — a small bag in hand teleports and warps during a spin; a big corner mirror spawns an out-of-sync double. For high-energy dance, drop the handbag and avoid large mirror walls; for a spinning skirt, write same-colour safety shorts into the outfit.

## What to deliver

1. **Original breakdown at a glance:** measured specs (aspect / frame rate / exact duration / audio), structure (one take or cut timestamps), 3–5 recreation handles (coordinates, anchors, beat, light, flaws), what was stripped (watermark / sticker / hard subtitles / black bars), and Muse reminders (split plan, quality expectation, sound handling).
2. **Plan A — image-to-video, first-frame driven:** first sentence locks frame 0, with the plain-ASCII first-frame path attached, image before text. Use the tier from step 3.
3. **Plan B — text-to-video / face-swap version:** no first frame needed; rebuild subject and scene with an 80–120 word English photographic description, then the same tier template.
4. **Clean first-frame image prompt (only when needed):** if the original first frame has a watermark/sticker or the face must be swapped for an original one — an 80–120 word English photographic description, checked by eye afterwards for a clean face, no sticker residue, no extra fingers, and head/eye positions close to the original frame 0.
5. **Final checklist:** no empty praise words; timeline covers 0.00 seconds continuously to the end of the segment; every coordinate, second and BPM has a measurement behind it; sound layer written (quiet clips included); negative list complete; left/right all "from the viewer's perspective"; subject paragraph identical across segments; first-frame filename plain ASCII.

## Rework (when the result is off)

Do not start over. Give the agent the original, the Muse result, the problem seen by eye, and the previous prompt, then:

1. Pull comparison frames from both videos at the same timestamps and pin down which single dimension drifted: framing coordinates, camera movement, fixed anchor, movement range, light/skin, or sound beat.
2. Change only the 1–2 sections that caused that drift; keep everything that already matches untouched.
3. If the problem is the original hitting a Muse physics limit (mirror double, fast small-bag glitch, Mandarin lip sync), say which element to delete or move to post-production instead of piling on adjectives.
4. Output a change log (which line changed, why) plus the full updated prompt ready to copy.

Example: "The camera pushed in on its own at second 4" → the framing section gets the two coordinate sets and "fixed camera throughout, no digital zoom" strengthened; the dance timeline is left alone.

## Check before use (facts that go stale)

Muse's limits change with versions. Before starting, spend two minutes re-checking: is the per-generation cap still 10 seconds? Is native output still 720p / 24fps? Do Chinese filenames still trigger a 400? Is first-frame upload still supported, and where is the entry point? Does the sound layer still take text description and not accept an uploaded song? What are the current reference-image count and size limits? If a fact cannot be re-checked, use the conservative value and say so in the delivery.

## Rules

- Write the timeline in real seconds, never "about" or "a bit faster".
- Every coordinate, BPM and cut point must have a measurement source. If it cannot be measured, do not write it.
- Reuse the subject-and-outfit lock paragraph word for word across segments.
- Write the negative list in full every time; do not rely on the model to behave.
- Fix the result first, rewrite second: a drifted video only gets 1–2 sections changed.

## Compliance

Only for learning, self-testing and the user's own material. Recreating someone else's video, stripping platform watermarks, or using someone else's face for commercial content can infringe — confirm the material's licence before publishing. Do not use "1:1 recreation" as a way around copyright. If a real person's face is used in a face-swap version, confirm portrait rights; for brand logos and film clips, confirm trademark and copyright. When publishing, credit the original as a secondary creation.

## Example

User: "用 muse-video-replica 拆这条：/path/to/dance.mp4" — a 6.0-second, 1080×1920, 30fps single-take outfit-change dance, 120 BPM.

1. ffprobe confirms 1080×1920, 30fps, 6.00 seconds; contact sheet shows one take, no cuts; audio peaks at 2.00 and 4.00 seconds line up with the two outfit changes.
2. Grid reads: head top at 2% of frame height leaning in at 0.00s, retreating to 20% by 3.50s; camera mount untouched. Anchor: thin black strap over the left shoulder, present in every frame.
3. 6 seconds, full-body dance → strong-verb tier, one segment, about 800 words. Timeline: 0.00–2.00s entry steps, 2.00s beat-drop turn with outfit change, 4.00s second change, 4.00–6.00s settle and hold.
4. Deliver: breakdown, Plan A (first-frame driven, image first), Plan B (text-only), final checklist. Sound layer: 120 BPM electronic beat, no dialogue; original song pasted in post, not uploaded.

If the result's camera drifts forward at second 4, rework only the framing section — add both coordinate sets and "fixed camera throughout" — and keep the dance timeline unchanged.
