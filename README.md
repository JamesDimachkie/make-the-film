# make-the-film

An Agent Skill for coding agents that make short films and motion pieces with synced picture and sound from an open brief.

<!-- Announcement media slot: drop hero poster/video link here once the announcement cut is approved -->

## What it does

`make-the-film` governs how an agent works from first frame to final export while leaving every creative choice — subject, look, pacing, renderer, and sound — to the maker.

1. **Find what happens.** Pick an animate subject and one causal sequence ("this happens, so that happens"), then render a first frame within minutes.
2. **Proof your biggest doubt.** Test the riskiest transition or contact point directly before building out the rest.
3. **Build to a workprint.** Get the full timeline running end to end with synced sound early, and keep that workprint as a baseline.
4. **Look, name, change.** Inspect frames where films break (first frame, last frame, every join, fast motion, small text), name what a viewer would miss, and fix the cause.
5. **Deliver what you saw.** Verify the finished file by measurement (clean decode, exact duration, A/V sync, loudness and true-peak headroom) and by eye on decoded frames, reporting unheard audio honestly.

## Contents

- [skills/make-the-film/SKILL.md](skills/make-the-film/SKILL.md) — the core five-step workflow.
- [skills/make-the-film/TOOLING.md](skills/make-the-film/TOOLING.md) — tested notes on headless Linux NVIDIA OpenGL/EGL, `ffmpeg` encoding, decode/loudness checks, contact sheets, and blind-audio reporting.
- [examples/prompts.md](examples/prompts.md) — short open briefs and optional workflow notes.

## Install

### Skills CLI (Claude Code, Codex, Cursor, Gemini CLI, Copilot, and others)

```bash
npx skills add JamesDimachkie/make-the-film
```

### Manual install

Copy `skills/make-the-film/` into your agent's skills directory (for example, `~/.claude/skills/make-the-film`, `~/.agents/skills/make-the-film`, or `.agents/skills/make-the-film` inside a project).

## Usage

Give your agent a short, open brief of one or two sentences and let it load `make-the-film`:

> Make a fast-paced 10-second animated miniature world or character piece with an instant frame-one hook and a twist payoff.

Two optional notes below a `---` divider pair well with an open brief:

- **Custom renderer:** Ask the agent to write the renderer for the film in its own code (using low-level libraries such as NumPy, OpenGL, CUDA, Skia, Cairo, or Pillow, with `ffmpeg` for encoding) rather than using a 3D package or video framework.
- **Workprint gate:** Ask for a lower-resolution workprint with synced stereo sound (for example, `960x540`) and pause for review before rendering a `1920x1080` master.

See [examples/prompts.md](examples/prompts.md) for more starting prompts.

## Requirements

- `ffmpeg` and `ffprobe` on `PATH`
- Optional: a Linux NVIDIA GPU with headless EGL or CUDA for hardware-accelerated rendering (see [skills/make-the-film/TOOLING.md](skills/make-the-film/TOOLING.md))

## Contributing and security

- See [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.
- See [SECURITY.md](SECURITY.md) for local execution scope and private vulnerability reporting.
- See [CHANGELOG.md](CHANGELOG.md) for release notes.

## License

Apache-2.0. See [LICENSE](LICENSE).
