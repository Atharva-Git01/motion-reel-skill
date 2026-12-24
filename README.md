# motion-reel

Give an AI coding assistant your website address and it makes a short, animated promo video of your product: an upright, phone-shaped reel (about 20 seconds in the example request below) built from screenshots of your real site, with music or sound effects. It is for business owners and builders who want a launch video without filming or video-editing software.

**Status:** working and still being refined. This repository has no sample video and no automated tests.

This is a "skill" for Claude Code: a folder of written instructions, plus helper scripts, that the assistant reads and follows.

> **AI agents:** read [AGENTS.md](AGENTS.md) first. It covers install, setup and how to start.

## What you supply

- The address of your product's website. If it does not load, or you have no site of your own, the assistant is told to stop and ask for another source or your own assets.
- Length, shape (upright, square or wide), brand colours and fonts, and a reference to imitate if you have one. It asks for what is missing.
- A music track, or ask it to synthesize one.
- A computer with the tools listed under Requirements, and an assistant that can run commands and look at images.

## What it does

- Captures your actual site at phone size (393x852 at 3x) and animates crops of it. The instructions forbid invented screens.
- Shows you a shot list before building, unless you already asked for the finished video.
- Reviews still frames for at least three rounds, scoring readability, motion, brand accuracy and more, until every score is 8 or higher. The assistant does the scoring.
- Puts picture and sound on one shared timeline, and includes a script that checks they line up.
- Measures loudness, frozen stretches and how cleanly the video loops, and delivers a share copy under 25 MB plus a sheet of still frames.
- Keeps an error log ([ERRORS.md](ERRORS.md), 29 entries: problems from earlier runs and a few precautions). The assistant reads it before each run and adds to it afterwards.

## How it works

The video is drawn by code on a web page. For any moment in time the page can paint exactly that frame, so a browser (driven by Playwright) photographs the frames one by one and ffmpeg joins them into a video.

```mermaid
flowchart LR
    A["Your website"] --> B["Phone-size screenshots"]
    B --> C["Timeline and shot list"]
    C --> D["Animated web page"]
    D --> E["Review of still frames"]
    E --> F["Rendered video with sound"]
```

In the one run timed in [ERRORS.md](ERRORS.md), the final render of 20 seconds at 60 frames per second took 9 minutes, and a 30 fps draft about 3.

## Requirements

| Tool | Version tested | Used for |
|---|---|---|
| Node.js | 24 (18 or newer should work) | Capturing and rendering |
| ffmpeg, including ffprobe | 8.0 | Encoding, loudness, quality measurements |
| Python | 3.12 (3.10 or newer should work) | Sound, contact sheets, quality measurements |
| Python packages | [requirements.txt](requirements.txt) | numpy, scipy, librosa, soundfile, pillow |
| Playwright and Chromium | Playwright 1.64 | Installed for each video project from [studio/package.json](studio/package.json) |

## Install

**Claude Code**, available in every project. macOS, Linux or Git Bash:

```bash
git clone https://github.com/Atharva-Git01/motion-reel-skill ~/.claude/skills/motion-reel
```

Windows PowerShell:

```powershell
git clone https://github.com/Atharva-Git01/motion-reel-skill "$HOME\.claude\skills\motion-reel"
```

Or download the ZIP, extract it, and rename the extracted folder to `~/.claude/skills/motion-reel`. For a single project, use `<project>/.claude/skills/motion-reel` instead.

**Other assistants:** put the folder anywhere and tell the assistant: *"Read AGENTS.md in this folder and follow it."*

## Setup (once per computer)

Open a terminal in the skill folder. On macOS, Linux or Git Bash on Windows:

```bash
bash setup.sh
```

On Windows PowerShell:

```powershell
powershell -ExecutionPolicy Bypass -File setup.ps1
```

Both check for Node, ffmpeg and Python, install any that are missing (with winget, Homebrew or apt), then install the Python packages. If a tool was just installed, open a new terminal and run the script again. The assistant also checks for these tools at the start of every reel, so this step is optional.

## Use

In Claude Code, type `/motion-reel` or ask:

> Make a 20 second vertical launch reel for https://example.com. Brand colors #1a1a1a and #f5e6d3, synthesize the music.

The assistant collects the inputs, captures the site, writes the timeline and shot list, builds and reviews the animation, renders it, checks it and hands you `final_share.mp4` with a contact sheet. Each video gets its own folder (by default `~/motion-studio-<name>`).

## Project structure

```
SKILL.md            the skill: steps, commands, hard rules
AGENTS.md           start here if you are an AI agent
ERRORS.md           error log and pre-flight rules
requirements.txt    Python packages
setup.sh, setup.ps1 one-time computer setup
studio/             copied into every video project
  CLAUDE.md         house rules for a film
  package.json      Playwright dependency
  explore.mjs       phone-size capture of a web address
  grab.mjs          desktop capture (wide videos only)
  render.mjs        video renderer
  stills.mjs        still frames at chosen times
  sheet.py          labelled contact sheet from stills
  audio.py          example synthesized score
  beats.py          beat grid from a music track
  compare.py        quality measurements and sync check
  check-prereqs.sh  tool check and install
  lib/motion.js     animation helpers
```

## Ground rules in the instructions

- Use only real product screens. Never invent them or scrape third-party listings.
- Never type location, login or personal data into the target site, and never check out.
- A reel made for a brand you do not own is a private test. Get the brand's permission before you publish it.

## Limits

- The assistant writes the video page for each film; there are no ready-made templates.
- `studio/audio.py` is an example score with fixed timings, to be rewritten for each video.
- The final loudness adjustment, sound mixing and share copy have no script; the assistant runs ffmpeg for them.
- Square and wide videos need their own layouts.
- The setup check looks for ffmpeg but not separately for ffprobe.

## Contributing

If a run hits a new problem and fixes it, the assistant appends an entry to `ERRORS.md` using the template at the bottom of that file. Pull requests with new entries are welcome.

## Use of this code

No license is granted: all rights reserved, © 2026 Atharva-Git01. You can view and fork this repo on GitHub. Ask the owner before reusing or redistributing it.
