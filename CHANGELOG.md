# Changelog

## 0.1.2 (2026-12-23)

- The repo is now `zentesimal/heygen-avatar-video-skill` (was `ai-avatar-video-automation`). Old links redirect. The plugin and marketplace are renamed too: if you installed the old name, run `/plugin marketplace add zentesimal/heygen-avatar-video-skill` and `/plugin install heygen-avatar-video-skill@heygen-avatar-video-skill`.
- Install with the [skills CLI](https://skills.sh/docs): `npx skills add zentesimal/heygen-avatar-video-skill`. The README shows the command and a skills.sh badge.

## 0.1.1

- The empty profile template (`skills/avatar-video/template/profile/`) now ships. Without it, first-run setup had nothing to copy and the README link was broken.
- README: frames from a finished short instead of placeholder cameras, and links to two videos made with the skill.

## 0.1.0

First public release.

- One skill, `avatar-video`, from idea to a finished talking-avatar video: destinations and thumbnail, optional reference-video analysis, script in a style you pick, voice (recorded, HeyGen, ElevenLabs or Fish Audio) with word timestamps, the whole HyperFrames edit with placeholder cameras, HeyGen avatar cameras, render, subtitles and a version per platform.
- Shorts two ways: cut from a long video, or planned as a short from the start.
- A private profile outside the skill (`~/.avatar-video/profile/`) for your avatar looks, voices, brand and rules.
- Brand colors and fonts from `brand.json`, with no code changes.
- Real examples: a long YouTube video's edit and versions, a short planned from scratch, and a reference analysis.
