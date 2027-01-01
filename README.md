# VidaSis

A free video editor for Windows and Mac that runs on your computer. Edit by hand, or say what you want and let your own AI do it on your timeline. No VidaSis account. No watermark.

![VidaSis with an open project](images/editor.png)

**[Download VidaSis at vidasis.app](https://vidasis.app)**

- **Windows:** Windows 10 or 11, 64-bit
- **Mac:** Apple chip (M1 or newer), macOS 13 or newer

This is a beta. Keep your original files. [Tell us what does not work](https://vidasis.app/#feedback), or [open an issue](https://github.com/elronnaranja/vidasis-app/issues).

## What it does

- **Edit by hand.** Cut, trim, titles, captions, colour, speed, transitions, and several video and audio tracks.
- **Edit with Claude Code.** Use your own Claude Code inside VidaSis. You install it and sign in yourself. You see each edit on the timeline, and you can undo it.
- **Copy a video.** VidaSis measures how a video is edited. Then the AI uses that style on your own video.
- **AI templates.** 37 ready requests for text, captions, effects, transitions, openings and movement.
- **Captions on your computer.** Download a voice model once. After that, captions are free and work without internet.

Codex and Antigravity do not work inside VidaSis yet. See the [roadmap](ROADMAP.md).

## Install

Download VidaSis only from vidasis.app or this page. Windows and macOS show a notice, because VidaSis has no paid signature yet. The [install guide](docs/INSTALL.md) shows each step.

To check your download, compare its SHA-256 with `SHA256SUMS.txt` in the [latest release](https://github.com/elronnaranja/vidasis-app/releases/latest).

Windows:

```powershell
Get-FileHash "$HOME\Downloads\VidaSis-Setup-*.exe"
```

Mac:

```bash
shasum -a 256 ~/Downloads/VidaSis-*.dmg
```

## Your privacy

Without AI, your videos and projects stay on your computer. When you use an online AI service, some data goes to that company. [See what goes where](docs/PRIVACY.md).

## More

- [Roadmap](ROADMAP.md)
- [What's new](CHANGELOG.md)
- [What it can and cannot do](docs/LIMITS.md)
- [Privacy and keys](docs/PRIVACY.md)
- [Beta terms](LICENSE)
- [Third-party notices](THIRD_PARTY_NOTICES.md)

The source code is not published here.

Made by [Elron Naranja](https://elronnaranja.com).
