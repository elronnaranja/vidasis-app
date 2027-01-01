# Privacy and keys

**Without AI, your videos, words and projects never leave this computer.** VidaSis has no account and no tracking. Its server listens on 127.0.0.1 only. Other websites cannot reach it, and the app answers only its own window. Programs that you run yourself under your own account, such as Claude Code, can use it: that is how they edit with you.

## Claude Code

Claude Code is your own program, not a part of VidaSis. You install it yourself. VidaSis starts it in a terminal view inside its window, as you installed it. You sign in to Claude Code itself. You can use a Claude plan, an API key, an Anthropic Console account or a cloud account. For a Claude plan, a page of its maker, Anthropic, opens in your browser. Codex and Antigravity are not ready inside VidaSis yet, so you cannot start them there.

**What goes to Anthropic.** What you type in Claude Code and what Claude Code reads goes to Anthropic, under your own account and its terms, unless you set Claude Code up for another service, such as a cloud account. Of a project it can read: the names of the project and its files, the transcript, captions, titles and markers, clip times and settings, your brief, the facts measured from a reference video, the quiet parts of your sound, the history of your AI requests in VidaSis with their answers, and pictures of both videos. Claude Code works in the VidaSis folder, so it can also open your other projects and the files there. VidaSis does not send it your video file or its sound, but both are in that folder, so Claude Code could open them.

**What VidaSis gives to Claude Code.** The name of the open project, the VidaSis guide for its commands, and the words that you let VidaSis put in, such as your request on the first page or a template. Attach puts in the name of a file and its id in the project, not the file itself. VidaSis only fills in the words. You press Enter.

**What VidaSis reads of your sign-in.** It asks Claude Code for its state and keeps only this: signed in, yes or no, the name of your plan, and if it has a plan, an API key or both. It throws the rest of the answer away at once. It does not read or save your password or your sign-in.

**What you type and see there** passes through VidaSis on this computer, also while you sign in. VidaSis holds it in memory and does not save it. Words that VidaSis keeps ready for Claude Code stay with the window until you put them in, throw them away or close VidaSis. VidaSis looks at the terminal screen to see if the prompt is free and if Claude Code is still at work. Claude Code keeps its own record of each conversation on this computer, as it does in any terminal. That record stays when you start a new chat or close VidaSis.

**What Claude Code may do.** VidaSis never answers a question of Claude Code for you, and it never turns off its checks. Your own settings for Claude Code decide what it asks you. VidaSis starts it with its own display settings, without your MCP servers, and without settings, hooks and servers that lie in the VidaSis folder. This counts for this window only.

**An API key or cloud account for Claude Code.** Sign in inside Claude Code, with "Sign in" or "Other ways to sign in", or put the key or cloud setup into Claude Code's own settings. On a Mac, a key that is set only in the terminal may not arrive, because an app from the Dock does not read the settings of the terminal. Claude Code decides if it uses your plan or a key. A key can cost money.

**Keys that Claude Code can see.** Claude Code gets the environment variables that VidaSis itself got when it opened. If `ANTHROPIC_API_KEY`, `GROQ_API_KEY` or `ELEVENLABS_API_KEY` is set there, Claude Code can see it. VidaSis does not give it the keys that you typed into VidaSis.

**Your request on the first page.** VidaSis keeps what you write there on this computer until you send it or clear it, also when you close VidaSis. It does not keep a link that you pasted there for a reference.

**The AI setup** saves your choices in the settings of VidaSis on this computer: your AI, how it works, that you agreed, and which AI you allowed. Nothing of it is sent.

You can also use Claude Code or another AI tool in its own app or in a terminal, in the VidaSis folder. Then the same things can be read, they go to the maker of that tool, and its own settings decide what it asks you.

## The list "What AI did"

VidaSis keeps this list on this computer, also after a restart. It is one small file for each project, in the `service/log` folder of VidaSis's own data:

- Windows: `%APPDATA%\VidaSis`
- Mac: `Library/Application Support/VidaSis` in your user folder

It holds the last 50 entries of a project. Each one has your request, the AI, the time, the steps and how it ended. It can also hold the reason why something did not work. It holds no answers of the AI. What you type in the terminal view of Claude Code is not in it: those entries say only "Edits in the terminal view", with the steps. Nothing of the list is sent, and it is not in the project or its ZIP.

The file goes when you delete the project in VidaSis. On Windows, all of them go when you uninstall VidaSis. On a Mac, they stay when you move VidaSis to the Trash.

## Updates, feedback and What's new

**Updates.** The app asks github.com if a newer version is there: a few seconds after it opens, and then every 6 hours. That is a normal download of one small file. GitHub sees your internet address, as with any download. VidaSis adds nothing about you or your videos. VidaSis downloads an update only when you click it, and checks the file before it installs.

**What's new** is a text inside the app. Nothing is downloaded for it. VidaSis saves the last version whose text it showed you, in its settings on this computer.

**Send feedback** opens the VidaSis page in your browser with the version number and Windows or Mac filled in. It sends only what you type there.

## A reference video

**From a file.** A video whose style you copy is measured on this computer. Nothing is sent, unless you tick "Also send up to 8 still pictures of it to Anthropic". The video itself is not kept. Your project keeps the measured facts. Small pictures of its shots, at most 24, stay in the project's `cache` folder on this computer. The pictures go away when you remove the reference or measure another one. They are never in an export or in the ZIP. Claude Code, or another AI tool that you run yourself, can read the facts and look at the pictures. Then it sends them to its own company, like the rest of what it reads.

**From a link.** When you use a link, this computer visits that site (YouTube, TikTok, Instagram, Facebook, X or Vimeo) and downloads the video from it, as a browser would. The site sees your internet address and which video it was. Links to other sites are refused. VidaSis does this with yt-dlp, a free program that you install yourself. It starts it without your settings for it, without plugins, without cookies and without a sign-in, and gives it none of your keys. Share links of Facebook and Instagram and short links of TikTok are opened first by VidaSis itself to find the video. The video goes into a temporary folder, is measured on this computer like a file, and is deleted after that, also when you cancel or when it fails. If VidaSis crashes, the folder goes at a later start. The link itself is not saved in your project or in a log, and VidaSis sends it nowhere else. While yt-dlp runs, other programs on this computer can see the link in the list of running programs. The name of the video becomes the name of the style in your project, and an AI tool can read that.

## What AI sends, and when

You see this list in the app and allow it before the first time.

| Action | Goes to | What |
|---|---|---|
| Talk to Claude in the tab With a key | Anthropic | What you type, your file names, the timeline, the transcript, the captions, your brief, and small still pictures when Claude looks at your video. If you picked a reference video to copy its style: its name, its measured facts and small still pictures of its shots, when Claude looks at it. Never a video or its sound |
| Propose an edit | Anthropic | Your request, the brief, the transcript, the captions, clip times and settings, and the notes of your reference style. No video, no pictures, no sound, no file names |
| Make captions or a transcript, only if you added a Groq key and allowed it: in Tagalog, and in every language if you chose Groq for every language or have no voice model on this computer. Auto captions in Edit, Text never sends the sound | Groq | The sound of the clips in the scope |
| Describe a reference video (off until you tick it) | Anthropic | Up to 8 still pictures of that reference. No sound, no file name |
| Make a voice-over | ElevenLabs | The words you typed and the voice you picked |

Quick draft, the measuring in "Copy a video" and all captions that do not go to Groq (see the table) run on this computer. The voice model itself comes from huggingface.co when you click Download. That site sees a normal download, nothing about you or your video.

Each company has its own rules on how long it keeps data. In December 2026 Anthropic keeps requests to Claude Opus 5.6 for 30 days. When that model declines a request, Anthropic may answer with another Claude model.

You pay the company directly for what you use. VidaSis shows the tokens it reports. It does not show an exact price, because it cannot know your plan.

## Where keys are kept

- **Until VidaSis closes:** in memory only. This is the default.
- **Remember on this computer:** on Windows, encrypted for your Windows account. On a Mac, in the Keychain.
- **From the computer itself:** on Windows and on a Mac, VidaSis also uses a key that is set as an environment variable (`ANTHROPIC_API_KEY`, `GROQ_API_KEY`, `ELEVENLABS_API_KEY`). It must be set for the app. On a Mac, a key that is set only in the terminal may not arrive when you open VidaSis from the Dock.
- **In a `.env` file** (only when you run the source code): plain text. Anyone who can read the folder can read the key. Use it only if you must.

Keys are never written to a project, a log, an exported ZIP or the browser. Never share a VidaSis folder that holds a `.env` file.

## When you share a project

"Move this project to another computer" makes a ZIP with your original files and the history of your AI requests. Videos from a phone can hold the place where you filmed. Send that ZIP only to people you trust. An exported MP4 holds none of this.
