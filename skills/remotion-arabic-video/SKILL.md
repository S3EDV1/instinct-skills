---
name: remotion-arabic-video
description: Use when making an Arabic video with the Remotion-MCP renderer - timeline JSON, voice, render queue, segmenting a long render, and checking the frames before delivering.
announce: I'm using the Remotion Arabic video skill on this.
---

# Remotion Arabic video

**Announce it:** "I'm using the Remotion Arabic video skill on this."

## The repo

`S3EDV1/Remotion-MCP` (public): Arabic video maker. Remotion renders from a timeline JSON, a local worker runs renders in the background, a web editor and an MCP server sit on the same core. Templates for 9:16, 16:9, 1:1, 4:5. Render logs and plans live in two private companion repos on the same account.

- `core/` - `validate.mjs`, `store.mjs`, `render.mjs`, `worker.mjs`.
- `scripts/task.mjs` - queue CLI: `submit`, `status`, `list`, `wait`, `validate`.
- `mcp/server.mjs` - MCP server; `render_video` returns a task id immediately.
- `editor/` - Arabic web editor. `timelines/` - timeline JSON files.

## Render

    npm ci
    node scripts/worker.mjs &
    node scripts/task.mjs submit --project timelines/instinct-ar.json --ratio 9x16
    node scripts/task.mjs wait <task-id>
    node scripts/task.mjs status <task-id>

States: `queued -> running -> done | failed`, and `stopped` when the worker is lost. A stopped task is never reported as running or done.

## Arabic rules

- Never split a word into letters and never add letter-spacing. Animate whole lines or words.
- The Cairo font must be loaded before the first frame.
- RTL is set on the container, not per string.
- Credits and dedication lines wrap badly in pills: put the name and the role on separate lines, or shorten the role to one word.
- An em dash between an Arabic name and an Arabic role sits oddly in RTL; use a line break or a colon.

## Voice

- Piper, Arabic voice `ar_JO-clartts-medium`.
- A scene can carry `audio: {kind:"tts", text, voice?, speed?}`. The runner synthesises every voiced scene before Remotion starts, reads the length from the WAV header, and sets the scene length to that plus about 0.35 s.
- Piper leaves roughly 0.2 s of leading silence; trim it, and measure the lead-in when the user says the voice starts late.
- A missing engine fails the task as `AUDIO_FAILED` naming the scene, rather than rendering a silent video. Read the state instead of assuming it worked.

## Long renders on a small box

A 1-core box did about 0.14 s per frame (153 frames in 22 s), so 1800 frames is about 4.5 minutes - past a single command's time limit. Split into segments of roughly 600 frames, render each as its own task, then join:

    ffmpeg -f concat -safe 0 -i list.txt -c copy out.mp4

`-c copy` stays valid only when every segment used identical encoder settings.

## Check before delivering

    ffmpeg -ss 12 -i out.mp4 -frames:v 1 /tmp/f12.png      # a middle scene
    ffmpeg -sseof -1 -i out.mp4 -frames:v 1 /tmp/f-last.png # the last frame
    ffprobe -show_streams out.mp4                          # audio length matches video

Open the frames and look at them: text clipped, a word split, a scene blank at the start, audio shorter than the picture. A render that finished is not a render that looks right.

## Done looks like

An MP4 the user actually receives, the frames you inspected, and a report saying which frames you checked and what they showed.
