# Privacy and keys

**Without AI, your videos, words and projects never leave this computer.** VidaSis has no account and no tracking. Its server listens on 127.0.0.1 only. Other websites cannot reach it, and the app answers only its own window. Programs that you run yourself under your own account, such as Claude Code or Codex, can use it: that is how they edit with you.

**Claude Code or Codex** is a separate program. When you use it on a project, that program sends what it reads (the transcript, clip times and settings) to its own company, under your account there.

**Updates.** While it is open, the app asks github.com a few times a day if a newer version is there. That is a normal download of one small file. It says nothing about you or your videos. VidaSis downloads an update only when you click it, and checks the file before it installs.

**Send feedback** opens the VidaSis page in your browser with the version number and Windows or Mac filled in. It sends only what you type there.

## What AI sends, and when

You see this list in the app and allow it before the first time.

| Action | Goes to | What |
|---|---|---|
| Propose an edit | Anthropic | Your request, the brief, the transcript, the captions, clip times and settings, and the notes of your reference style. No video, no pictures, no sound, no file names |
| Make captions, only if you choose Groq | Groq | The sound of the clips in the scope |
| Describe a reference video (off until you tick it) | Anthropic | Up to 8 still pictures of that reference. No sound, no file name |
| Make a voice-over | ElevenLabs | The words you typed and the voice you picked |

Quick draft, captions with a downloaded voice model and "Match a reference video" run on this computer. The voice model itself comes from huggingface.co when you click Download. That site sees a normal download, nothing about you or your video.

Each company has its own rules on how long it keeps data. In December 2026 Anthropic keeps requests to Claude Opus 5.6 for 30 days. When that model declines a request, Anthropic may answer with another Claude model.

You pay the company directly for what you use. VidaSis shows the tokens it reports. It does not show an exact price, because it cannot know your plan.

## Where keys are kept

- **Until VidaSis closes:** in memory only. This is the default.
- **Remember on this computer:** on Windows, encrypted for your Windows account. On a Mac, in the Keychain.
- **From Windows itself:** VidaSis also uses a key that you set as an environment variable (`ANTHROPIC_API_KEY`, `GROQ_API_KEY`, `ELEVENLABS_API_KEY`).
- **In a `.env` file** (only when you run the source code): plain text. Anyone who can read the folder can read the key. Use it only if you must.

Keys are never written to a project, a log, an exported ZIP or the browser. Never share a VidaSis folder that holds a `.env` file.

## When you share a project

"Move this project to another computer" makes a ZIP with your original files and the history of your AI requests. Videos from a phone can hold the place where you filmed. Send that ZIP only to people you trust. An exported MP4 holds none of this.
