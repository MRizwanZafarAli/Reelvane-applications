# Reelvane

**Long video in, captioned short clips out. Runs on your own computer.**

Reelvane finds the strong moments in a long video or podcast, cuts them into vertical clips, adds word-by-word captions
and tells you why each clip was picked. Your videos stay on your computer.

![The clips made from one video](screenshots/clips.png)

## Download

Get the newest version from **[Releases](../../releases/latest)**.

| System | File | Needs |
|---|---|---|
| Windows | `Reelvane-…-Windows-Setup.exe` | Windows 10 or 11 |
| Mac | `Reelvane-…-Mac-AppleSilicon.dmg` | A Mac with Apple silicon (M1 or newer) |
| Linux | `Reelvane-…-Linux-x86_64.tar.gz` | 64-bit Linux, Ubuntu 22.04 or newer |

## Set up

**1. Install FFmpeg** (the free tool that reads and writes video). Reelvane does not include it.

| System | Command |
|---|---|
| Windows | `winget install Gyan.FFmpeg` |
| Mac | `brew install ffmpeg` ([Homebrew](https://brew.sh)) |
| Linux | `sudo apt install ffmpeg` |

**2. Install Reelvane.**

- **Windows:** run the setup file. The app is not code-signed yet, so Windows may warn you: choose *More info*, then
  *Run anyway*.
- **Mac:** open the `.dmg` and drag Reelvane to Applications. It is not notarised yet, so macOS blocks the first start:
  open *System Settings → Privacy & Security* and choose *Open Anyway*.
- **Linux:** unpack the file and run `Reelvane/Reelvane`.

**3. Choose an AI (for better clip picking and writing).** In *Settings*, use a free local model with
[Ollama](https://ollama.com), or your own Gemini or Claude API key.

The first video takes longer, because Reelvane downloads its speech model once.

## What it does

### Make clips
Drop in a video or paste a link to a video you own or may use. Pick the shape (9:16 and more) and press **Make clips**.

![New project](screenshots/new.png)

### See why each clip was picked
Every clip has a score, a short reason and warnings to check before you post. Edit it, or download the video and its
subtitles.

![Scores and checks](screenshots/clip-scores.png)

### Style your captions
Ten ready looks, your own fonts and colours, and a preview before you render.

![Caption styles](screenshots/captions.png)

### Find ideas with the agent team
Agents look for videos that did far better than usual for their channel, work out what they share, and write new ideas
and scripts for you. Nothing is posted for you.

![Agent team](screenshots/agents.png)

### And more
Screen recording, live clipping, trend radar, story writer, voice-over with your own voice, brand kits, campaigns, a
post calendar and automation.

![Home](screenshots/home.png)

## Good to know

- No tool can promise views.
- These downloads do not include the built-in computer voice.
- Face following, picture search and studio sound need extra model files that are not in the downloads yet.
- Use videos that are yours, or that you have permission to use.
- This is an early release. The Mac and Linux versions are new and have had little testing.

## Licence

Free to download and use. Not open source: see [LICENSE](LICENSE). Parts made by others keep their own licences: see
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

Copyright © 2026 MRizwanZafarAli
