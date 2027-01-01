# What it can and cannot do

## It can

- Import MP4, MOV, MKV and WebM video, common sound files and pictures. Phone video with a changing frame rate and HDR video are converted to a steady frame rate and normal colour.
- Export H.264 MP4 in 9:16, 16:9, 1:1, 4:5 and 4:3, 1080 pixels on the short side. Export only the sound as MP3 or WAV. On a Mac it is M4A or WAV.
- Cut, trim, move, change the speed, play backwards, freeze, crop, turn, zoom, keyframes, masks, green screen, colour and filters, 37 transitions, titles, animated cards, shapes, captions with word timing and SRT files.
- Extract the audio of a video, use several audio tracks, fade, reduce background noise, change a voice, and make music softer under speech.

## It cannot

- Work with Codex or Antigravity inside VidaSis. They are not ready yet. Claude Code works there in a terminal view. You install it yourself, and you need a Claude plan, an API key, an Anthropic Console account or a cloud account for it.
- Copy the style of a reference video exactly. It measures cuts, the length of each shot, the pace, brightness, colour, pauses and loudness, and guesses where somebody speaks. It finds most jump cuts and punch-ins in one talking shot, not all of them, and marks cuts it doubts. A cut can also be a graphic, a window that opens, a page that scrolls or a bump of the camera. A flash while the picture moves fast can be counted as a cut. With fewer than about 12 pictures a second, jump cuts are harder to tell from movement. An AI can look at up to 24 pictures of the shots for captions and titles. Exact fonts, effects, soft transitions and music are not recognised.
- Put a video from a link on the timeline. A link works only in "Copy a video", to measure how that video is edited. Save a video you may use as a file first.
- Open every link. It needs the free tool yt-dlp, which you install yourself. It takes one public video of at most 10 minutes and 500 MB from YouTube, TikTok, Instagram, Facebook, X or Vimeo. Private videos, videos that need a sign-in, live videos and playlists do not work. These sites change often: when links stop working, update yt-dlp, or save the video and drop the file. Some of these sites do not allow downloads in their terms. Use only videos you are allowed to use.
- Track a face, remove a background that is not a green screen, or make pictures. Voice-overs need your own ElevenLabs account.
- Keep HDR in the export, or export 4K.
- Export with the graphics card. It uses the processor.
- Write captions in Chinese, Japanese, Thai and other scripts without spaces as you know them. They get a space between the letters.

## Good to know

- **"Export the marked part only" is fast, not instant.** VidaSis cuts the video into pieces and draws only the changed ones. A change to the colour of the whole video, or to the style of all captions, draws many pieces again.
- **AI makes mistakes.** Look at the changes before you apply them. Automatic captions in Taglish need a read before you post.
- **The pointers named Planner, Cutter, Captions, Motion and Audio are editing roles.** One model fills several of them, one after another. Two move together only when two pieces of work really run at the same time.
- **Undo** goes back to when you opened VidaSis. After you close it, your work is there, but the old steps are not.
- **Space:** each project keeps a copy of your files plus previews. You can delete the `cache` folder of a project. VidaSis makes it again. Marked parts that you exported are in it too, so save a copy of those first.
- **Windows and macOS warn you** when you install it, because VidaSis has no paid signature.
- **The app itself is not protected yet.** A program that already runs on your computer can change the VidaSis app, because this beta has no paid signature yet, on a Mac or on Windows.
- **One window at a time** per projects folder. A second start opens the one that is running.
- **Claude Code inside VidaSis:** a stop or closing VidaSis ends Claude Code and what it started. A program that Claude Code started in the background and left alone at once can go on running. It can normally not edit your projects with `./vidasis` any more, but it can still do other things on your computer. On Windows the same is true for all programs that are left when Claude Code ends by itself. If VidaSis says that Claude Code does not end, or that something may still run: close VidaSis and open it again first. Closing takes the terminal away and tries once more to end all of it. Restart the computer only if the program is still there after that. Two things VidaSis cannot stop: a program that hides who started it can still use `./vidasis`, and any program on your computer can write to the project file directly. So read what Claude Code asks before you say yes.
- **While Claude Code edits:** the timeline is locked from its first VidaSis command until its screen has stood still for about four seconds. Before that, and while it waits for your answer, you can edit too. **Stop** on the timeline closes Claude Code; what it changed stays. **What AI did** lists only edits from the Claude Code inside VidaSis, not from one that you opened elsewhere.
- **Keys from the terminal:** on a Mac, an app that you open from the Dock may not get a key or cloud setup that is set only in the terminal. This is true for Claude Code inside VidaSis and for VidaSis's own keys. Sign in inside Claude Code, or put the setup into its own settings. Add the other keys in VidaSis, in Settings.
- **Words in the terminal:** closing VidaSis takes away words that you did not send yet.

## Not tested yet

Links in "Copy a video" were tried with a real video on YouTube only, and not on Windows. The Mac app is new and has had less testing than the Windows app. Claude Code inside VidaSis was tried on one Windows 11 computer, with the program from its own installer. A Claude Code from npm was not tried there. Its sign-in with a real API key, Console account or cloud account was not tried: only with a Claude plan. The AI connections against the real Anthropic, Groq and ElevenLabs services: the tests use a stand-in server on this computer. Computers with 16 GB of memory.
