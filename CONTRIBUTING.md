# Contributing to Claude Video Skills

Thanks for helping Claude get better at making and editing videos! Pull requests and skill submissions are welcome from anyone.

## How to submit a skill

1. **Fork** the repo and create a branch: `git checkout -b add-<skill-name>`
2. **Add your skill** in `skills/<skill-name>/` with a `SKILL.md`:

   ```markdown
   ---
   name: auto-captions
   description: Generate and burn in captions for a video using Whisper and FFmpeg. Use when the user asks to caption or subtitle a video.
   ---

   # Auto captions

   Step-by-step instructions for Claude...
   ```

3. **Keep it self-contained.** Put helper scripts in `scripts/` and longer docs in `references/`. List any tools it needs (FFmpeg, Python packages, Node) at the top of `SKILL.md`.
4. **Test it** with Claude Code on a real video and mention what you tried in the PR.
5. **Update the README** skills table with one line for your skill.
6. **Open a pull request.**

## Guidelines

- One skill per folder, one focused job per skill.
- Write the `description` so Claude knows when to use it: say what it does and when.
- Don't commit large video files; use short sample clips or links.
- No secrets, API keys or copyrighted media.

## Ideas and bugs

Have an idea but no time to build it? [Open an issue](https://github.com/Brodypen/claude-video-skills/issues) and tag it `skill idea`.
