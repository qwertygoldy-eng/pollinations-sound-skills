---
name: sound-storyboard
description: Generate a narrated audio story with matching AI artwork panels. Takes a topic or theme and produces a sequence of narrated scenes, each with a Pollinations image and Pollinations TTS audio, stitched into a shareable storyboard page. Use when the user wants to create a story, visual narration, audiobook-style piece, or illustrated audio scene.
---

# Sound Storyboard

Create an illustrated narrated story: for each scene, generate artwork (Pollinations
image), narration audio (Pollinations audio), and assemble a small HTML player page
with synchronized image + audio playback.

## When to use

- "make a story about X", "create a narrated scene", "illustrated audio story"
- "storyboard this idea", "make a sound postcard about X"
- Any request combining narration + visuals.

## Prerequisites

No API key is required to *try* it: Pollinations accepts keyless requests for a
free tier. For production use, users connect their own balance via
[Pollinations Pay](https://github.com/pollinations/pollinations/blob/main/BRING_YOUR_OWN_POLLEN.md)
— never paste keys into chat; use `polli auth login` or a `<polli-connect>` element.

## Workflow

### 1. Plan the scenes

Ask the LLM for a storyboard breakdown (Pollinations text model works):

```
POST https://gen.pollinations.ai/v1/chat/completions
{"model":"openai/gpt-5.4-nano","messages":[
  {"role":"system","content":"You are a storyboard writer. Output JSON: [{\"image_prompt\":\"...\",\"narration\":\"...\"}]"},
  {"role":"user","content":"<TOPIC>"}],"max_tokens":600}
```

Keep image prompts concrete and visual (subject, setting, style). Keep narration
under 30 words per scene — audio generation is billed per second.

### 2. Generate each panel image

```
GET https://gen.pollinations.ai/image/{image_prompt}?model=black-forest-labs/flux.1-schnell&width=1024&height=576&nologo=true
```

The flux.1-schnell model is the cheapest image model and returns quickly. Save
each image as `panel_01.jpg`, `panel_02.jpg`, ...

### 3. Generate narration audio

```
GET https://gen.pollinations.ai/audio/{narration_text}?model=openai/tts-1&voice=nova
```

Save as `narr_01.mp3`, `narr_02.mp3`, ...

### 4. Assemble the player

Write a single `storyboard.html` that shows each panel while its audio plays:

```html
<!doctype html>
<html><head><meta charset="utf-8"><title>Sound Storyboard</title>
<style>
body{background:#111;color:#eee;font-family:sans-serif;max-width:760px;margin:2rem auto;padding:0 1rem}
.panel{margin:2rem 0}img{width:100%;border-radius:12px}
audio{width:100%;margin-top:.5rem}
h2{font-size:1rem;color:#9cf}
</style></head><body>
<!-- for each scene:
<div class="panel"><h2>Scene 1</h2><img src="panel_01.jpg"><audio controls src="narr_01.mp3"></audio></div>
-->
</body></html>
```

### 5. Optional: one audio file for the whole story

Concatenate narration audio with ffmpeg (if installed):

```
ffmpeg -i "concat:narr_01.mp3|narr_02.mp3|narr_03.mp3" -acodec copy full_story.mp3
```

## Error handling

- `402 PAYMENT_REQUIRED` on any Pollinations call → the user's key budget is
  exhausted; tell them to top up at enter.pollinations.ai/top-up. Keyless free
  tier may also hit budget flaps — retry once with a different `referrer` query
  param before giving up.
- `429` → wait 10 seconds, retry once.
- Image/audio generation is async: first request can take 30–60s. Poll the same
  URL with the same seed if it times out; the result may be cached.

## Example session

User: "make a sound storyboard about a lighthouse keeper's last night"
1. LLM returns 4 scenes (arrival, the storm, the wreck, dawn).
2. flux.1-schnell paints each panel (stormy sea, lantern light, etc.).
3. openai/tts-1 narrates each scene in a calm voice.
4. `storyboard.html` shows panel + audio pairs; user opens it in any browser.
