# Talking avatar video from a script: write it, voice it and time it to the word

To turn a script into a talking avatar video that looks edited rather than generated, you need three things before the avatar: a script written in lines you can cut on, a voice, and a time for every word of that voice. [heygen-avatar-video-skill](https://github.com/zentesimal/heygen-avatar-video-skill), a free Claude Code skill, walks you through all three and then uses the word times to cut cameras, place cards and burn in captions. This guide covers the script and the voice.

## 1. Pick a script style

The skill offers styles with an example line each, or you describe your own. The style stays the same from the first line to the last:

- **Friend chat:** YouTube explainers and personal brand; advice from someone who did it
- **Presentation:** company videos, product launches, results for clients or investors
- **Podcast:** longer videos (8 minutes or more), opinion, commentary, interviews
- **Tutorial:** how-to videos and setup guides the viewer follows along with
- **Storyteller:** case studies, founder stories, a hook that needs tension

You can also add your own style; it's saved in your profile.

## 2. Write the script in lines you can cut on

You choose how: you write it and the skill tidies it into lines, you give the points and edit a draft, or you rewrite a draft until it sounds like you. Either way you approve it line by line.

The result is `script.md`, one row per spoken line:

```
| # | Block | Text (what you say)                      | Cam | On screen (idea)     |
| 0 | Hook  | I make videos like this in minutes.      | A   | Result first         |
| 1 | Hook  | Here's the setup, start to finish.       | B   | Card: the 3 steps    |
```

Rules that make the edit work later:

- Short lines, one idea each. A cut can only land between words.
- No line that only makes sense if you see the screen.
- For a short: 30 to 60 seconds (about 100 to 150 words), the hook in the first 2 seconds.
- Planning shorts from a long video? Mark the lines that stand alone.

`script-voice.txt` holds the same text with `[pause]` between blocks, for recording or generating the voice.

## 3. Get the voice, with a time for every word

Every option ends in the same two files, `voice.wav` and `voice-timestamps.json` (one entry per word with `text`, `start_time`, `end_time`), so nothing downstream changes.

| Voice              | How                                                                          | Word timing                                           |
| ------------------ | ---------------------------------------------------------------------------- | ----------------------------------------------------- |
| Your own recording | Read `script-voice.txt` in a quiet room, 30 to 50 cm from the mic            | `tts_voice.py align` (faster-whisper, free and local) |
| HeyGen voice       | `create_speech_without_player` through the HeyGen MCP, `withTimestamps true` | Returned by HeyGen                                    |
| ElevenLabs         | `tts_voice.py elevenlabs script-voice.txt . --voice <id>`                    | From the characters ElevenLabs returns                |
| Fish Audio         | `tts_voice.py fish script-voice.txt . --voice <id>`                          | Timed after, with whisper or ElevenLabs               |

Recording it yourself usually sounds the most natural: your own emphasis and pauses. Mistakes are fine; repeat the sentence and the alignment finds it. If fewer than 85 % of the words match the script, a word was skipped or changed: the skill tells you, and you fix the script or the take.

API keys (`ELEVENLABS_API_KEY`, `FISH_API_KEY`) come from your environment or a `.env` file; the skill never asks for them in the chat.

## 4. Fix one line without redoing the voice

- A longer pause: `voice_edit.py insert-silence voice.wav voice-timestamps.json --at <s> --dur <s>`
- A rewritten line: generate or record only that block and splice it with `voice_edit.py replace`. Loudness is matched and every later timestamp shifts.

Then the voice is leveled to -16 LUFS, and the avatar lip-syncs to that exact file.

## 5. The timed script

`timed_script.py` prints every sentence with its start, end and the pause before it (pauses over 0.6 s in bold). It's useful to re-record with the same rhythm, and it's what the edit reads: cuts go 0.1 s before a sentence, cards appear on the word they illustrate, captions highlight the word being said.

## 6. From the timed script to the avatar

With the timestamps, the skill builds the whole edit in [HyperFrames](heygen-hyperframes-video-editing.md) with placeholder cameras, you approve a draft, and only then the HeyGen avatar is generated from the same `voice.wav` for each camera angle. See [Automate HeyGen avatar videos with Claude Code](automate-heygen-videos-with-claude-code.md) for the full pipeline.

## Install

```
/plugin marketplace add zentesimal/heygen-avatar-video-skill
/plugin install heygen-avatar-video-skill@heygen-avatar-video-skill
```

Then ask Claude Code "make a video about <your topic>" or "timed script".

## FAQ

**Will it write the script for me?**
It drafts if you ask, but the message and the words are yours: it asks rather than inventing claims, and you approve every line.

**Can I clone my voice?**
With ElevenLabs, `tts_voice.py clone` is there for your own voice, and only with your go-ahead for that run.

**What does an AI voice cost?**
ElevenLabs and Fish Audio bill per character on your plan. A 3-minute script is about 3,000 to 3,500 characters, and the skill tells you the count before generating.

## Related guides

- [Edit HeyGen avatar videos with HyperFrames](heygen-hyperframes-video-editing.md)
- [HeyGen MCP in Claude Code](heygen-mcp-claude-code.md)
- [AI shorts from an avatar video](ai-shorts-from-avatar-video.md)
- [Back to the README](../README.md)
