# HeyGen AI avatar video skill for Claude Code: script to talking-avatar videos and shorts

[![skills.sh](https://skills.sh/b/zentesimal/heygen-avatar-video-skill)](https://skills.sh/zentesimal/heygen-avatar-video-skill)

An open-source Claude Code skill that turns your script into a finished HeyGen talking-avatar video (a long YouTube video, shorts, or both) with cuts between camera angles, cards, captions, real B-roll and sound, timed to the word. For founders, marketers and creators who explain their product or ideas on video without filming every take. With or without a reference video whose format you want to copy.

Built and used by [Zentesimal](https://zentesimal.com/?utm_source=github&utm_medium=oss&utm_campaign=heygen-avatar-video-skill) for our own videos. Free and MIT-licensed.

![Frames from a short made with the skill: the HeyGen avatar on two cameras, the skill running in Claude Code, step cards and burned-in captions](docs/preview.png)

## Made with it

Both videos were made end to end with this skill. The short explains how it works.

<table>
  <tr>
    <td align="center" valign="top">
      <a href="https://www.youtube.com/shorts/C4ARxvq8F_k"><img src="docs/video-short.jpg" width="240" alt="Short: I make videos like this in minutes with Claude"></a><br>
      <b>Short (41 s):</b> how the skill makes a video
    </td>
    <td align="center" valign="top">
      <a href="https://youtu.be/5n3INshWLbk"><img src="docs/video-long.jpg" width="560" alt="Long video: I built a blog that writes and fixes itself"></a><br>
      <b>Long YouTube video:</b> two cameras, cards, B-roll and sound
    </td>
  </tr>
</table>

## Quickstart

1. **Install the skill** in Claude Code:

   ```
   /plugin marketplace add zentesimal/heygen-avatar-video-skill
   /plugin install heygen-avatar-video-skill@heygen-avatar-video-skill
   ```

   Or with the [skills CLI](https://skills.sh/docs):

   ```bash
   npx skills add zentesimal/heygen-avatar-video-skill
   ```

   Or copy `skills/avatar-video/` into `~/.claude/skills/` (every project) or your project's `.claude/skills/`.

2. **Install the tools** once: the [HyperFrames](https://github.com/heygen-com/hyperframes) plugin for Claude Code, plus `node`, `python3` and `ffmpeg` (`brew install ffmpeg` on macOS, `sudo apt install ffmpeg` on Debian or Ubuntu, `winget install ffmpeg` on Windows).

3. **Ask**: "make a video about &lt;your topic&gt;" (or "make a short", or "make a video like this one: &lt;file or link&gt;"). The first time, it sets up your private profile with a few questions: your name, your HeyGen avatar looks, your voice, your brand colors and fonts, and your rules for every text.

## What you get

In one folder per video: the script, the voice with word timestamps, the whole edit as HyperFrames HTML you can keep changing, `CUTS.md` (every cut, graphic and sound, with why), the final MP4, subtitles, and a version per destination (YouTube upload pack with chapters and thumbnails, shorts, an X cut).

## What it does

You decide what the video says; the skill walks you through the rest, one approved step at a time:

1. **Destinations and starting point:** YouTube, Shorts, Reels, TikTok, X, LinkedIn; your thumbnail; optionally a reference video to copy its format.
2. **Script** in the style you pick, then **voice** (yours, HeyGen, ElevenLabs or Fish Audio), timed word by word.
3. **The whole edit before any avatar is paid for:** cuts, cards, captions, real B-roll and sound, with placeholder cameras.
4. **Only the avatar the edit needs** (HeyGen, one or more angles), the render, and **a version per destination**.

Nothing is published for you: you get the files and the text, and you post them. Credits are only spent after you say yes, with the amount.

## Use cases

- **YouTube explainers with your avatar:** a long video with two camera angles, chapters and an upload pack. See [automating HeyGen videos with Claude Code](docs/automate-heygen-videos-with-claude-code.md).
- **Shorts, Reels and TikToks:** cut from a long video or planned as a short from the start. See [AI shorts from an avatar video](docs/ai-shorts-from-avatar-video.md).
- **Product demos and tutorials with real screens:** your site, product or repo captured and scrolled on screen. See [real B-roll for avatar videos](docs/add-b-roll-to-ai-avatar-videos.md).
- **Copying a format you like:** a reference video cut into shots and measured, then rebuilt with your own content.
- **One video, every platform:** YouTube, Shorts, X, LinkedIn and Instagram versions from the same edit.

## Alternatives

Other ways to make AI avatar videos, and when each fits better:

| Option                                                                  | What it is                                                               | Best when                                                                                                                                        |
| ----------------------------------------------------------------------- | ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| **HeyGen app and Video Agent**                                          | HeyGen's own editor; Video Agent builds a video from one prompt          | You want a video fast and are happy editing inside HeyGen                                                                                        |
| **[HeyGen official skills](https://github.com/heygen-com/skills)**      | HeyGen's agent skills for creating avatars and videos from coding agents | You want HeyGen's own building blocks and will design the edit yourself                                                                          |
| **[HyperFrames](https://github.com/heygen-com/hyperframes) on its own** | HeyGen's open-source HTML-to-video framework                             | You want motion graphics or edits with no avatar                                                                                                 |
| **n8n or Make with the HeyGen API**                                     | Workflow templates: script in, avatar clip out                           | You need unattended, scheduled clips at volume                                                                                                   |
| **Synthesia, Colossyan and similar**                                    | Hosted avatar video platforms                                            | Training and corporate videos built in a web editor                                                                                              |
| **Open-source lip-sync (Duix.Avatar, MuseTalk)**                        | Self-hosted talking-head models                                          | You want no avatar vendor and have a GPU                                                                                                         |
| **This skill**                                                          | Claude Code + HeyGen + HyperFrames, step by step                         | You want an edited video (cuts, cards, B-roll, sound, shorts) from your own script, with the avatar generated last and only where it's on screen |

What this skill adds on top of HeyGen: the whole edit is built and approved with placeholder cameras before any avatar credits are spent, every cut lands on a spoken word, and the edit stays as code you can change.

## Guides

- [How to automate HeyGen avatar videos with Claude Code](docs/automate-heygen-videos-with-claude-code.md)
- [HeyGen MCP in Claude Code: make avatar videos without an API key](docs/heygen-mcp-claude-code.md)
- [Edit HeyGen avatar videos with HyperFrames](docs/heygen-hyperframes-video-editing.md)
- [Talking avatar video from a script: write it, voice it and time it to the word](docs/talking-avatar-video-from-script.md)
- [Add B-roll to AI avatar videos with real screens](docs/add-b-roll-to-ai-avatar-videos.md)
- [Make YouTube Shorts, Reels and TikToks with an AI avatar](docs/ai-shorts-from-avatar-video.md)

## FAQ

**Do I need a HeyGen API key?**
No. It uses the [HeyGen MCP](docs/heygen-mcp-claude-code.md) with OAuth and your plan's credits, or HeyGen's AI Studio by hand.

**Is it free?**
The skill is MIT-licensed and the editing runs on your computer. You pay only for what you use on your own accounts: HeyGen for the avatar, and ElevenLabs or Fish Audio if you pick an AI voice.

**Can I use it without a HeyGen avatar?**
The edit takes any video file per camera, but the avatar steps are built for HeyGen.

**Does it post the video for me?**
No. You get the MP4, subtitles and an upload pack with titles, description and thumbnails, and you publish.

## Your profile

Your avatar ids, voice, brand colors and fonts, and copy rules live outside the skill in `~/.avatar-video/profile/` (or `$AVATAR_VIDEO_PROFILE`), so updating the skill never touches them. Templates: [`skills/avatar-video/template/profile/`](skills/avatar-video/template/profile/).

## Requirements

### Required

- **Claude Code** with the [HyperFrames plugin](https://github.com/heygen-com/hyperframes), which renders the edit to video
- **`node`, `python3` and `ffmpeg`**
- **A HeyGen account with your avatar**, used through the HeyGen MCP or by hand in AI Studio (you pick the plan)

### Optional

ElevenLabs (`ELEVENLABS_API_KEY`) or Fish Audio (`FISH_API_KEY`) for an AI voice, `faster-whisper` to time a voice you recorded, `yt-dlp` to analyse a reference video from a link, and Chrome or Chromium (`CHROME_PATH`) for real page captures.

Keys come from your environment or a `.env` file; the skill never asks for them in the chat. No account with us, no telemetry: the only network calls are the services above, when the step you approved needs them.

## Built by Zentesimal

[Zentesimal](https://zentesimal.com/?utm_source=github&utm_medium=oss&utm_campaign=heygen-avatar-video-skill) builds AI agents that answer and resolve customer support conversations. We make our own videos with this skill, and the examples in [`skills/avatar-video/examples/`](skills/avatar-video/examples/) are real ones.

The descriptions the skill writes end with one credit line, `Made with heygen-avatar-video-skill (open source): <link>`. Set `credit: false` in your `profile.yaml` to remove it. Nothing of ours appears in the video itself.

## License

MIT for code and docs ([`LICENSE`](LICENSE)). Bundled fonts and sound effects keep their own licences ([`THIRD_PARTY.md`](THIRD_PARTY.md)); the woodblock pops are CC BY 3.0, so credit them where you publish or swap them for your own. The Zentesimal name is a trademark and isn't covered by the MIT licence.
