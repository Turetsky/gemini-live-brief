# Gemini Live → Claude Code brief

A single self-contained web page that lets you **talk to Gemini while sharing your screen**, then
**auto-writes a structured implementation brief** (Markdown) that Claude Code executes.

No build step, no server, no install — it's one HTML file you open in Chrome.

## The idea

Claude has no native audio (it can't "hear"), so live voice must come from an audio-native model.
Instead of forcing Claude into the live loop, this app splits the work:

1. **Talk** — Gemini Live (voice + screenshare) is your planning partner.
2. **Brief** — when you're done, `gemini-2.5-pro` reads the whole transcript and writes a clean
   `claude-brief-*.md`.
3. **Build** — you point Claude Code at that brief and it does the actual coding.

You talk to a fast model, a smart model writes the brief, Claude builds it.

## Run it

1. Open `gemini-live.html` in Chrome.
2. Paste a **Gemini API key** in the key box (get one at https://aistudio.google.com/apikey —
   "Create API key", which auto-enables the Gemini API). It's saved in your browser (localStorage),
   never in this file.
3. (Optional) Open **Context** and paste background so Gemini knows your projects, or load a `.md`/`.txt`.
4. Pick a **Mode** and **Voice**, keep "Share my screen" checked, click **▶ Start**.
5. Allow the mic, pick a Chrome tab / screen, and talk.
6. Click **🏁 End & Save Brief** → a `claude-brief-<timestamp>.md` downloads to your Downloads folder.

In Claude Code (WSL) read the newest one:

```bash
ls -t /mnt/c/Users/yjtur/Downloads/claude-brief-*.md | head -1
```

## Modes (speed vs quality)

| Mode | Model | Thinking | Feel |
|------|-------|----------|------|
| **Fast** (default) | `gemini-3.1-flash-live-preview` | off | ~0.5 s — snappy, instant transcript |
| Balanced | `gemini-3.1-flash-live-preview` | on | ~1.5 s |
| Rich voice | `gemini-2.5-flash-native-audio-preview-12-2025` | off | ~1.5 s — most natural voice |
| Max | native audio | on | ~1.5 s — richest + reasoning |

- **Fast** uses a separate speech-to-text (your words appear instantly) + text-to-speech.
- **Rich/Max** use **native audio** — the model hears and speaks directly (more natural, but heavier,
  and your transcript only appears once the model processes the turn).

The brief is always written by **`gemini-2.5-pro`** (a one-time text call at the end, where latency is free).

## How it works (tech)

- **Live:** raw WebSocket to `BidiGenerateContent`. Mic → 16 kHz PCM chunks; screen → 1 JPEG every N sec;
  audio back at 24 kHz, played gapless. Native VAD / barge-in.
- **English-pinned:** `speechConfig.languageCode = "en-US"` + a system-prompt instruction.
- **Auto-reconnect:** on an abnormal drop it reconnects itself (up to 6 tries, 0.5→4 s backoff) while
  keeping the mic/screen alive; the transcript is preserved across reconnects.
- **Context** is prepended to the live system prompt and included when the brief is written.
- All settings (key, mode, voice, context) persist in `localStorage`.

## Files

- `gemini-live.html` — the whole app (this source copy has the API key redacted to `YOUR_GEMINI_API_KEY`).
- The keyed, runnable copy lives at `C:\Users\yjtur\gemini-live.html`.

## Cost

~15–35¢ per 5-minute screen conversation on Fast mode (Gemini Live pricing).
