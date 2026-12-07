# Claude Video Skills

**Claude Code skills for making and editing videos** — reusable [Agent Skills](https://docs.claude.com/en/docs/claude-code/skills) that teach Claude how to cut, caption, script, animate and render videos with tools like FFmpeg, Remotion and Python.

> 🎬 **Submissions wanted!** Have a skill that helps Claude make or edit videos? [Open a pull request](#submit-a-skill) — every useful skill gets added.

## What are Claude skills?

Skills are folders with a `SKILL.md` file (instructions plus optional scripts and references) that Claude Code loads when a task matches. They turn one-off prompts like "trim this clip and add captions" into repeatable video workflows.

## Skills in this repo

| Skill | What it does |
|---|---|
| _coming soon_ | Trimming and cutting with FFmpeg, auto captions and subtitles, Remotion motion graphics, short-form (TikTok, Reels, Shorts) reformatting, thumbnails, video scripts |

## Ideas we'd love to see

- **Editing:** trim, cut silences, join clips, crop and resize for vertical video
- **Audio:** remove noise, normalize loudness, add music, transcribe
- **Captions:** generate SRT/VTT subtitles, burned-in captions, translations
- **Creation:** Remotion or Manim animations, slideshow videos, screen recording edits
- **Publishing:** YouTube titles, descriptions, chapters and thumbnails

## Install

Clone into your Claude skills folder:

```bash
git clone https://github.com/Brodypen/claude-video-skills.git ~/.claude/skills/claude-video-skills
```

Or copy a single skill folder from `skills/` into `~/.claude/skills/` (personal) or `.claude/skills/` (per project).

## Skill layout

```
skills/
  <skill-name>/
    SKILL.md        # name, description, instructions
    references/     # optional docs Claude reads on demand
    scripts/        # optional helper scripts (ffmpeg, python, node)
```

## Submit a skill

Anyone can contribute. To submit a skill:

1. Fork this repo.
2. Add a folder under `skills/` named after your skill, e.g. `skills/auto-captions/`.
3. Include a `SKILL.md` with `name` and `description` front matter and clear instructions.
4. Add a row for it to the table above.
5. Open a pull request describing what the skill does and how you tested it.

See [CONTRIBUTING.md](CONTRIBUTING.md) for details. Not sure where to start? [Open an issue](https://github.com/Brodypen/claude-video-skills/issues) with your idea.

## Related

- [claude-web-skills](https://github.com/Brodypen/claude-web-skills): Claude Code skills for building websites

## License

MIT
