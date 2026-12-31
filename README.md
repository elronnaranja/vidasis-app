# VidaSis

A free video editor for Windows that stays on your computer. Cut your video, add titles and captions, and export an MP4. No account. No watermark.

![VidaSis with an open project](images/editor.png)

**[Download VidaSis for Windows](https://github.com/elronnaranja/vidasis-app/releases/latest)** (Windows 10 or 11, 64-bit)

See it first: [elronnaranja.com/vidasis-app](https://elronnaranja.com/vidasis-app/). A Mac version is in testing.

This is a beta. Keep your original files, and [tell me what does not work](https://elronnaranja.com/vidasis-app/#feedback). You can also [open an issue](https://github.com/elronnaranja/vidasis-app/issues).

## Install

1. Download **VidaSis-Setup** from the [latest release](https://github.com/elronnaranja/vidasis-app/releases/latest).
2. Open the file. Windows may show "Windows protected your PC", because VidaSis has no paid signature yet. If the file came from this page, click **More info**, then **Run anyway**. If you got it anywhere else, stop.
3. Follow the setup. VidaSis opens.

To check your download, compare its SHA-256 with the one in the release:

```powershell
Get-FileHash "$HOME\Downloads\VidaSis-Setup-0.1.1-beta.exe"
```

## Update

VidaSis tells you when a new version is ready. Click **Update VidaSis**. It closes, updates and opens again. Your projects stay. Version 0.1.0 cannot do this yet: download the new setup file one time and open it.

## What it does

- **Quick draft** shortens long pauses, evens the volume and writes captions. You see every change first, and one Undo takes it all back.
- **Captions on your own computer.** Download a voice model once. After that, captions are free and work without internet, in English, Tagalog, Taglish and many other languages.
- **Titles, motion scenes and styles** for Reels, TikTok, YouTube and feed posts.
- **Quick fixes.** Change one part, and VidaSis draws only that part again.

## Use it with Claude Code or Codex

If you already use one of them, it can edit your open project with your own plan. Open Claude Code or Codex in the **VidaSis** folder in your user folder and ask for a change. A pointer on the timeline shows each edit while it happens.

## Optional, with your own key

- An Anthropic key plans edits from your own words.
- An ElevenLabs key makes voice-overs.
- A Groq key makes captions online.

You type the key in the app. VidaSis forgets it when you close the window, or keeps it encrypted on your computer if you choose that. You pay those companies directly.

## More

- [What it can and cannot do](docs/LIMITS.md)
- [Privacy and keys](docs/PRIVACY.md)
- [Beta terms](LICENSE)
- [Third-party notices](THIRD_PARTY_NOTICES.md)

The source code is not published here.

Made by [Elron Naranja](https://elronnaranja.com).
