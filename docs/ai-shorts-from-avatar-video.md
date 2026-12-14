# Make YouTube Shorts, Reels and TikToks with an AI avatar

There are two ways to get vertical shorts with your AI avatar: cut them from a long video you already made, or plan a short from the start with its own hook and script. [heygen-avatar-video-skill](https://github.com/zentesimal/heygen-avatar-video-skill), a free Claude Code skill, does both with HeyGen avatars, and ends with a clean file for YouTube Shorts, a version for X and an upload pack. This guide explains when to use each route and what makes an avatar short work in a vertical feed.

## Choose the route

| Route                                    | When                                                     | What it costs                                                 |
| ---------------------------------------- | -------------------------------------------------------- | ------------------------------------------------------------- |
| **A. Cut from a long video**             | A long video exists with moments that stand alone        | Nothing new: its cameras and voice are reused                 |
| **B. Planned as a short from the start** | The short is its own piece, with its own hook and script | Its own voice, and avatar clips only where the avatar appears |

## Route A: shorts cut from a long video

1. Pick 2 to 4 moments of 30 to 60 seconds that make sense on their own. The skill shows each with its first and last line for you to approve.
2. Each short is laid out at 1080x1920: the long video's slides or B-roll on top, one camera below switching angles on the long video's own cuts, a one-line banner saying what the video is about (for whoever lands mid-scroll), a big hook card for the first 3 seconds and burned-in captions.
3. An SRT per short if you want one, and a cover inside the safe zone.
4. Each upload pack links to the full video once it's live.

The worked example is in [`skills/avatar-video/examples/video-versions/shorts/`](../skills/avatar-video/examples/video-versions/shorts/).

## Route B: a short planned from the start

- **30 to 60 seconds, one idea**, about 100 to 150 words.
- **Hook in the first 2 seconds**, tied to the cover if you have one: a question to the viewer, or the result first.
- **Value before method:** what the viewer gets, not every step of how.
- **A clear close:** what to do next, and where the link is.
- **You choose which lines show the avatar**; the rest is B-roll or a split screen (content on top, presenter below).

## What makes an AI avatar short work

- **A flat voice loses the scroll.** With AI voices, more pitch variation at the start of each block, and listen for statements that end going up (they sound like questions); regenerate just that line.
- **One idea per frame, slower than it feels.** Too many cuts and cards make a short feel rushed. Quick lists go on one screen.
- **Made for 9:16.** B-roll composed vertically; a letterboxed 16:9 slide looks wrong.
- **Burned-in captions**, because Shorts, Reels and X often play muted.

## The HeyGen settings for vertical avatar clips

- `aspectRatio "9:16"` with **`fit "cover"`**, 1080p. Without `fit`, HeyGen letterboxes a 16:9 look inside the vertical frame and you pay for the clip again.
- Generate only the lines where the avatar is on screen, each with 0.5 to 1 s of buffer so the cuts can still move.
- For a shot that shows the whole person across the width, the skill generates that line letterboxed and places the band over a blurred copy of itself (the ffmpeg recipe is in `references/shorts.md`).

## Delivery per platform

| Platform       | What you get                                                                                                                         |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| YouTube Shorts | The clean render, plus the cover as a separate 1080x1920 image                                                                       |
| Reels, TikTok  | The same vertical file with burned-in captions                                                                                       |
| X              | A version with the cover as the first 0.5 s (X has no custom thumbnail); any SRT shifted 0.5 s                                       |
| Pack           | 3 title options, description with links and credits, tags, `containsSyntheticMedia: true`, a pinned comment to post after publishing |

Nothing is uploaded for you; you publish.

## Install

```
/plugin marketplace add zentesimal/heygen-avatar-video-skill
/plugin install heygen-avatar-video-skill@heygen-avatar-video-skill
```

Then ask Claude Code "make a short", "a short from scratch", or "make shorts from the video".

## FAQ

**Do I need a long video first?**
No. Route B makes a short from scratch.

**How long should an avatar short be?**
30 to 60 seconds works on YouTube Shorts, Reels and TikTok alike.

**Can I use a different look or avatar in the same short?**
Yes. Different looks can share the screen, for example in a split hook.

## Related guides

- [Talking avatar video from a script](talking-avatar-video-from-script.md)
- [Add real B-roll to AI avatar videos](add-b-roll-to-ai-avatar-videos.md)
- [Automate HeyGen avatar videos with Claude Code](automate-heygen-videos-with-claude-code.md)
- [Back to the README](../README.md)
