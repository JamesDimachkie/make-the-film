# make-the-film

An Agent Skill for coding agents that make short films or motion pieces with synced picture and sound from an open brief.

The skill covers how to work, leaving the subject, look, and sound to the maker. It pushes the agent to settle on a concrete animate subject, prove the riskiest visual or transition first, reach an end-to-end workprint early, revise by inspecting rendered frames, and verify the delivered file by both measurement and eye.

## Contents

- `skills/make-the-film/SKILL.md` — the core five-step workflow.
- `skills/make-the-film/TOOLING.md` — tested technical notes on headless GPU OpenGL, `ffmpeg` encoding, loudness and peak checks, contact sheets, and honest reporting for unheard audio.

## Install

Copy `skills/make-the-film/` into your agent's skills directory, or install the repository directly with the Skills CLI once published:

```bash
npx skills add <owner>/make-the-film
```

## Usage

Give your agent a short, open creative brief in plain language (one or two sentences) and let it load `make-the-film`:

> Make a fast-paced 10-second animated miniature world or character piece with an instant frame-one hook and a twist payoff.

Two optional operational notes pair well with an open brief when you want tighter control:

- **Custom renderer:** Tell the agent to write the renderer for the film in its own code (using low-level libraries such as NumPy, OpenGL, CUDA, Skia, Cairo, or Pillow, with `ffmpeg` for encoding) rather than pulling in a heavy 3D package or video framework.
- **Workprint gate:** Ask the agent to deliver a lower-resolution workprint with synced stereo sound (for example, `960x540`) and pause for review before rendering a `1920x1080` master.

## Requirements

- `ffmpeg` and `ffprobe` on `PATH`
- Optional: a Linux NVIDIA GPU with headless EGL or CUDA for hardware-accelerated rendering (see `skills/make-the-film/TOOLING.md`)

## License

Apache-2.0. See [LICENSE](LICENSE).
