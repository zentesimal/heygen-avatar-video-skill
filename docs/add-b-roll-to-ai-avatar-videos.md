# Add B-roll to AI avatar videos: real screens, timed to what the avatar says

A talking avatar alone holds attention for a few seconds. B-roll fixes that, but generic AI-generated footage rarely shows the thing you're talking about. [heygen-avatar-video-skill](https://github.com/zentesimal/heygen-avatar-video-skill), a free Claude Code skill, adds B-roll made of **real** material instead: captures of the actual pages, products and searches you mention, animated as browser and phone scenes and timed to the word the avatar says. This guide shows the kinds of B-roll it makes and how to add them.

## Real B-roll vs AI-generated B-roll

|          | AI-generated B-roll                             | Real-screen B-roll (this skill)               |
| -------- | ----------------------------------------------- | --------------------------------------------- |
| Source   | A video model from a prompt                     | A capture of the actual page, product or post |
| Good for | Concepts you can't film                         | The specific thing you're talking about       |
| Cost     | Credits per clip                                | Free; a headless Chrome capture               |
| Risk     | Looks generic; can show things that don't exist | Shows exactly what the viewer will find       |

If your video mentions a site, a tool, a repo or a search, the real screen convinces more than an illustration of it.

## The B-roll scenes

| Scene                | What the viewer sees                                                        |
| -------------------- | --------------------------------------------------------------------------- |
| `site_scroll`        | A real page inside a browser window, scrolling                              |
| `browser_search`     | A browser opening a search engine, the query typed, the results             |
| `ai_answer`          | A question typed into an AI chat, then an answer that cites a source        |
| `post_cite`          | A real post shown as a customer question, then an AI answer citing it       |
| `phone_notification` | A phone lock screen with a notification whose items light up                |
| Your recordings      | Screen recordings or footage you provide, full screen or picture-in-picture |

Each one can play as `pip` (B-roll with the presenter in a window in the corner) or `full` (full screen, no presenter; keep those short).

## How to add it

1. **Tell it what's real.** At the decisions step the skill asks what real screens or footage exist: a site, a product, a repo, recordings.
2. **Capture the page.** `scripts/site_capture.sh URL out.jpg [height]` opens a tall headless Chrome window and crops from the top, which also drops cookie banners stuck to the bottom. It needs Chrome or Chromium (`CHROME_PATH` to point at it).
3. **Place it on the word.** In `gen.py`, the scene starts on the word that introduces it, for example `site_scroll(cid, T(4, "dashboard"), E(5, "done"), image, url)`.
4. **Preview just that range.** For a new B-roll idea, render only that stretch (`render --start X --end Y`) and look at it before adding it to the whole video.
5. **Check the reason.** Every B-roll entry is written to `CUTS.md` with why it's there.

## Rules that keep B-roll working

From mistakes already paid for on real videos:

- **Real page captures beat mockups.** A browser typing the query sells "it searches" better than a diagram.
- **A URL or repo said out loud goes on screen too.**
- **Remove B-roll that repeats what's said** without adding anything.
- **Keep the presenter around.** In long videos the presenter is never gone for more than a few seconds; `pip` keeps them on screen.
- **In vertical shorts, compose for 9:16.** A 16:9 slide letterboxed in a vertical frame looks wrong; stack formats instead of placing them side by side.
- **Third-party logos and faces get flagged** before they're used.

## Install

```
/plugin marketplace add zentesimal/heygen-avatar-video-skill
/plugin install heygen-avatar-video-skill@heygen-avatar-video-skill
```

Then ask Claude Code to "add B-roll" to a video in progress, or "make a video about <your topic>" to start one.

## FAQ

**Does it generate AI B-roll?**
No. It builds B-roll from real captures and your own recordings. If you want generated clips, drop them in as recordings.

**Does it work with any avatar video?**
The scenes are HyperFrames compositions, so they work on any edit the skill builds. The cameras are usually HeyGen avatar clips, but any video file works as a camera.

**Is it free?**
The skill is MIT-licensed and the captures are local. Only the avatar (HeyGen) and AI voices cost credits, on your own accounts.

## Related guides

- [Edit HeyGen avatar videos with HyperFrames](heygen-hyperframes-video-editing.md)
- [Automate HeyGen avatar videos with Claude Code](automate-heygen-videos-with-claude-code.md)
- [AI shorts from an avatar video](ai-shorts-from-avatar-video.md)
- [Back to the README](../README.md)
