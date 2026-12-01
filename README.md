# Sound Storyboard

An **agent skill + web app** that turns a topic into an illustrated, narrated
storyboard: AI-written scenes, Flux artwork, TTS narration — all through one
Pollinations API. Built for [Pollinations quest #20020](https://github.com/pollinations/pollinations/issues/20020).

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

## What it does

1. **Writes** the storyboard — GPT (Pollinations text model) breaks your topic into 4 scenes with image prompts + narration lines.
2. **Paints** each panel — `black-forest-labs/flux.1-schnell` (cheapest image model).
3. **Narrates** each scene — `openai/tts-1` voice.
4. **Assembles** a single `storyboard.html` player: panel + synced audio per scene.

## Files

| Path | What it is |
|---|---|
| `sound-storyboard/SKILL.md` | The agent skill ([Agent Skills format](https://agentskills.io/)) — drop it into any coding agent (Claude Code, Codex, Cline). The agent then builds full storyboards from a one-line prompt. |
| `sound-storyboard/storyboard.html` | Frontend-only web app. Open it in a browser, sign in with **Pollinations Pay** (`<polli-connect>`), spend from your own balance. No server needed, no keys pasted. |

## How the skill works (agents)

Give the agent: `make a sound storyboard about <topic>`. The skill instructs it to:

1. `POST /v1/chat/completions` (model `openai/gpt-5.4-nano`) → scene JSON
2. `GET /image/{prompt}?model=flux.1-schnell` → panels
3. `GET /audio/{text}?model=openai/tts-1` → narration
4. Write `storyboard.html` player with the results

## How the web app works (users)

Open `storyboard.html` → click the **Pollinations sign-in** button → type a
topic → get the storyboard. Every generation is billed to the *user's own*
Pollen via [Pollinations Pay](https://github.com/pollinations/pollinations/blob/main/BRING_YOUR_OWN_POLLEN.md).
Users never touch API keys — the `<polli-connect>` element handles the session.

## Billing notes

- Keyless requests work on a small free tier (rate-limited per IP) — fine for a quick demo.
- Real usage flows through the signed-in user's balance: ~9 Pollen / 1M text tokens,
  Flux panels ≈ 0.002 Pollen each, TTS ≈ 0.000015 Pollen per audio token.
- A typical 4-scene storyboard costs well under 0.05 Pollen.

## License

MIT.
