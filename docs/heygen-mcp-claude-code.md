# HeyGen MCP in Claude Code: make avatar videos without an API key

The HeyGen MCP server lets Claude Code create HeyGen avatar videos, voices and assets directly from your terminal. You connect it once with OAuth (no API key), and every video it makes uses the credits of your existing HeyGen plan. This guide shows how to connect it, which MCP tools an avatar video actually needs, and how [heygen-avatar-video-skill](https://github.com/zentesimal/heygen-avatar-video-skill) uses them to make a finished, edited video rather than a single raw clip.

## What you need

| Requirement                 | Notes                                                                    |
| --------------------------- | ------------------------------------------------------------------------ |
| Claude Code                 | The CLI, desktop app or IDE extension                                    |
| A HeyGen account            | Remote MCP works on every HeyGen plan; usage draws on the plan's credits |
| An avatar of you            | Or of someone who agreed. HeyGen asks for consent when you create it     |
| `node`, `python3`, `ffmpeg` | Only if you use the skill below to edit the video                        |

## 1. Connect the HeyGen MCP server

Run this in your terminal (from [HeyGen's Claude Code docs](https://www.heygen.com/docs/mcp/claude-code)):

```bash
claude mcp add --transport http -s user heygen https://mcp.heygen.com/mcp/v1/
```

`-s user` adds HeyGen to every project; leave it out to add it to the current project only. Then, inside Claude Code, run `/mcp`, choose `heygen` and approve access in the browser. It shows as `connected` when it's done.

There is no key to paste anywhere: the MCP signs in with your HeyGen account. If you want to call HeyGen from your own app, a server or a tool like n8n, that's the HeyGen API with an API key instead; the MCP sign-in only works from supported agents, for your own account.

## 2. The MCP tools an avatar video uses

Asking "make a HeyGen video" in a chat gives you one clip. To get a video you'd publish, a few tools are called in a fixed order. These are the ones the skill uses:

| Step                         | MCP tool                                                              | What it does                                                         |
| ---------------------------- | --------------------------------------------------------------------- | -------------------------------------------------------------------- |
| Check the balance            | `get_account_info`                                                    | Credits before and after generating                                  |
| Pick the presenter           | `list_avatar_looks`                                                   | Your avatar's looks, one per camera angle                            |
| Voice (optional)             | `create_speech_without_player` with `withTimestamps true`             | A HeyGen voice with a time for every word                            |
| Upload your audio            | `create_asset_upload`, `complete_asset_upload`                        | The final voice file every camera lip-syncs to                       |
| Generate a camera            | `create_video_from_avatar` with `audioAssetId`                        | One avatar clip, with the look and a motion prompt                   |
| Wait for it                  | `get_video`                                                           | Poll until it's done; a clip can take 15 to 25 minutes on a busy day |
| Cancel                       | `delete_video`                                                        | The only way to stop a clip that's rendering                         |
| Create an avatar (first run) | `create_avatar_consent`, `create_photo_avatar`, `create_avatar_looks` | Consent first, then a photo avatar with one look per camera          |

Two details that cost a regeneration if you miss them:

- **Vertical clips need `aspectRatio "9:16"` with `fit "cover"`.** Without `fit`, HeyGen letterboxes a 16:9 look inside the vertical frame.
- **Downloads fail inside Claude Code's sandbox.** Run the download step with the sandbox off; don't work around a network filter.

## 3. Let the skill drive the MCP

[heygen-avatar-video-skill](https://github.com/zentesimal/heygen-avatar-video-skill) is an open-source Claude Code skill that uses those tools as one step of a full pipeline: script, voice timed to the word, the whole edit built in [HyperFrames](heygen-hyperframes-video-editing.md), and only then the avatar. Install it in Claude Code:

```
/plugin marketplace add zentesimal/heygen-avatar-video-skill
/plugin install heygen-avatar-video-skill@heygen-avatar-video-skill
```

Then ask "make a video about <your topic>". On the first run it lists your looks with `list_avatar_looks` and asks which one is each camera (A front, B three-quarter), and saves the ids in a private profile so the next video reuses them.

What changes compared with calling the MCP yourself:

- **The avatar is generated last.** The cut list, cards, captions, B-roll and sound are built first with placeholder stills, and you approve a full draft before any credits are spent.
- **Only the ranges on screen are generated.** From the approved cuts it lists where each camera appears and generates one clip per range (with 0.5 to 1 s of buffer on each side) when that saves credits.
- **Every camera uses the same audio file**, so the cuts between angles stay in sync. `check_cam.sh` compares speech starts and pauses against the voice.
- **Calm motion prompts by default.** Without them avatars tend to raise their eyebrows and widen their eyes, and the side camera turns to face the lens.
- **It asks before spending.** It says what it's about to generate and checks the balance with `get_account_info` before and after.

## Without the MCP

The same pipeline works by hand: the skill gives you the audio, the look and the motion prompt, you render the clip in HeyGen's AI Studio and drop the file in the video folder. A clip costs the same in AI Studio and through the MCP.

## FAQ

**Do I need a HeyGen API key for Claude Code?**
No. The remote MCP uses OAuth tied to your HeyGen account. An API key is for apps and servers that call HeyGen without you.

**Does it spend separate API credits?**
No. MCP usage draws on the credits included in your HeyGen plan.

**Can it publish the video for me?**
The skill never uploads or posts anything. You get the MP4, subtitles and an upload pack, and you publish.

## Related guides

- [Automate HeyGen avatar videos with Claude Code](automate-heygen-videos-with-claude-code.md): the whole pipeline, step by step
- [Edit HeyGen avatar videos with HyperFrames](heygen-hyperframes-video-editing.md)
- [Talking avatar video from a script](talking-avatar-video-from-script.md)
- [Back to the README](../README.md)
