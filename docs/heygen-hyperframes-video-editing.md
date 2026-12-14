# Edit HeyGen avatar videos with HyperFrames: cuts, cards and captions timed to the word

[HyperFrames](https://github.com/heygen-com/hyperframes) is HeyGen's open-source framework for rendering HTML, CSS and animation into MP4. Used together with a HeyGen avatar, it turns a raw talking-head clip into an edited video: cuts between camera angles, cards, word captions, B-roll and a sound map. [heygen-avatar-video-skill](https://github.com/zentesimal/heygen-avatar-video-skill) generates that HyperFrames edit for you in Claude Code, from the voice's word timestamps, so every cut and card lands on a spoken word.

## Why edit in HyperFrames instead of a timeline

- **The edit is code.** One `gen.py` per video writes `index.html` and the compositions. Moving a cut, rewording a card or changing a color is an edit and a re-run, not an hour of dragging clips.
- **Timed to the word.** The voice comes with a start and end time per word, so you place things by what is said: `T(line, "word")` is the start of that word, `CUT(t)` cuts 0.1 s before it.
- **Built before the avatar exists.** Cameras are placeholder stills until the edit is approved, then the real HeyGen clips drop in on the same timeline.
- **Every decision is written down.** The build writes `CUTS.md`: the cut list, the graphics map and the sound map, each with the reason.

## Setup

1. Install the [HyperFrames plugin](https://github.com/heygen-com/hyperframes) for Claude Code, and `node`, `python3` and `ffmpeg`.
2. Install the skill:

   ```
   /plugin marketplace add zentesimal/heygen-avatar-video-skill
   /plugin install heygen-avatar-video-skill@heygen-avatar-video-skill
   ```

3. Ask Claude Code to "make a video", or "edit the avatar video" if you already have the voice and the avatar clips.

## How the edit is built

`scripts/new_video.sh <dir>` starts a video folder with a `mockup/` (fonts, sound effects and a starter `gen.py`). Then `gen.py`, built on `scripts/hfvideo.py`:

1. `V.setup(HERE, voice_ts, script_md, dur)` loads the word timestamps and the script (`size=(1080, 1920)` for vertical).
2. `V.shots([...])` is the cut list. Each shot is a camera (`cam`), B-roll with the presenter in a corner (`pip`), a chapter card, or full-screen B-roll (`full`). `V.punch([...])` adds 120 % zooms.
3. Cards and graphics in time order (catalog below).
4. `V.build(...)` writes the HyperFrames project and `CUTS.md`.

Then, from inside `mockup/`, `hyperframes check --json`, `snapshot --at t1,t2` on every new graphic, and a draft render. Brand colors and fonts come from your profile's `brand.json`, and the words on graphics ("Step 01", "Source") follow the video's language.

## Graphics catalog

| Call                   | What it shows                                                  |
| ---------------------- | -------------------------------------------------------------- |
| `name_card`            | Lower third with the presenter's name                          |
| `card`                 | Brand card with a label, title and subtitle                    |
| `pill`, `pill_row`     | Numbered pills                                                 |
| `listcard`             | A list that fills as each item is said                         |
| `captions`             | Word-by-word captions with a highlighted word                  |
| `chapter`              | Full-screen "Step 0N" card with a chime                        |
| `ai_answer`            | A question typed into an AI chat and an answer citing a source |
| `browser_search`       | A browser opening a search engine and typing the query         |
| `site_scroll`          | A real page in a browser, scrolling                            |
| `post_cite`            | A real post shown as a question, then an AI answer citing it   |
| `phone_notification`   | A phone lock screen with a notification                        |
| `typing`, `prompt_box` | Typing with caret and key clicks; a prompt to copy             |
| `subscribe`            | End card                                                       |
| `add`, `sfx`           | Any custom HTML scene or sound effect                          |

## Default editing rules

These come from `references/DESIGN.md`, and you can change any of them:

- Cut 0.1 s before a sentence; never the same camera twice in a row.
- A change every 5 to 7 seconds in long videos; the presenter never gone for more than a few seconds.
- A graphic only when it adds something the voice doesn't say.
- Music about 25 dB under the voice, a pop on every card, a chime on chapters; voice at -16 LUFS and the final mix near -14 LUFS.

## Rendering

- Draft: `render -f 25 -q draft -o renders/<name>-vN.mp4`. A 3:30 draft at 25 fps took 2 to 3 minutes on our machine, so the skill runs it in the background.
- Preview a range: `render --start X --end Y` (pass both; `--start` alone fails).
- Before the final render, `grep -c 'class="clip tag"' index.html` must return 0, so no placeholder stills are left.

## FAQ

**Is HyperFrames free?**
Yes. It's open source and renders locally. HeyGen credits are only spent on the avatar clips.

**Can I use my own footage instead of a HeyGen avatar?**
The edit takes any video per camera. The skill is built around HeyGen avatars, but a camera file is a camera file.

**Can I copy the format of a video I like?**
Yes. The skill cuts a reference video into shots, measures its rhythm per kind of shot, and builds your edit from that baseline, with your own content.

## Related guides

- [Automate HeyGen avatar videos with Claude Code](automate-heygen-videos-with-claude-code.md)
- [Add real B-roll to AI avatar videos](add-b-roll-to-ai-avatar-videos.md)
- [AI shorts from an avatar video](ai-shorts-from-avatar-video.md)
- [Back to the README](../README.md)
