# 📺 YouTube

Transcripts, video analysis, clips and channel scripts.

| Name | Type | What it does | Good for | Install | Cost |
|---|---|---|---|---|---|
| [Claude Video](https://github.com/bradautomates/claude-video) | Skill | The agent watches any video: frames and transcript | video analysis, youtube, transcripts | `/plugin marketplace add bradautomates/claude-video` | Free* |
| [Baoyu YouTube Transcript](https://github.com/JimLiu/baoyu-skills) | Skill | Transcript in full sentences, with chapters and speakers | youtube, transcripts, summaries | `npx skills add JimLiu/baoyu-skills --skill baoyu-youtube-transcript` | Free |
| [YouTube Clipper](https://github.com/op7418/Youtube-clipper-skill) | Skill | Captioned clips from long videos | youtube, clips, subtitles | `npx skills add https://github.com/op7418/Youtube-clipper-skill` | Free |
| [YouTube Agent Skill](https://github.com/Jakeschincariol/youtube-agent-skill) | Skill | Script, title, retention and more for your channel | youtube, scripts, titles, retention | `git clone https://github.com/Jakeschincariol/youtube-agent-skill.git` | Free |
| [YouTube Skills](https://github.com/ZeroPointRepo/youtube-skills) | Skill | YouTube transcripts, search, channels and playlists | youtube, transcripts, video research | `npx skills add ZeroPointRepo/youtube-skills --skill youtube-full` | Free* |

`*` in the Cost column means optional paid parts or restrictions, explained in the entry's notes below.

## Details

The full notes for each entry, in the same order as the table.

> [!TIP]
> - **Understanding videos:** use **Baoyu YouTube Transcript** when only the speech matters, because it is cheaper. Use **Claude Video** when the visuals matter (editing, thumbnail, what is on screen).
> - **Video ideas:** [last30days](productivity.md) researches what people are saying about a topic. The YouTube sources need extra setup.
> - **Clips for Shorts:** see also [Claude Shorts](video.md), in the Video section.

<details>
<summary><b>Claude Video</b>: the agent watches any video</summary>

**Cost:** Free* (Whisper API transcription is paid; local Whisper is free) · **Works with:** Claude Code, claude.ai, Codex, Cursor, Copilot, Gemini CLI and more than 50 agents

Lets the agent watch a video: it downloads it, extracts frames, transcribes it and hands everything to Claude to analyze.

**What it does:**
- **Input:** a link (YouTube, Loom, TikTok, X, Instagram and hundreds of other sites supported by `yt-dlp`) or a local file (`.mp4`, `.mov`, `.mkv`, `.webm`).
- **Speech:** first fetches the video's own subtitles. When there are none, it transcribes the audio with Whisper.
- **Image:** extracts frames with FFmpeg, adjusting the rate and number of frames to the length so the context does not overflow.

**When to use:** to analyze a competitor's video (pacing, editing, what is on screen), review your own before publishing, understand a video tutorial or investigate a bug from a screen recording. Example: `/watch` followed by the link and your question.

**Adoption:** about 19.8k stars and 18.8k installs. Updated often.

**Requirements:** Python, FFmpeg and `yt-dlp`. On a Mac with Homebrew it installs the last two by itself; on Linux and Windows it shows the commands. A Whisper API key is needed only if the video has no subtitles and you do not use local Whisper.

> [!WARNING]
> - Each frame is an image sent to the model. Long videos use much more of your plan than a transcript does.
> - It does not log in to anything: public links and local files only.
> - Local Whisper downloads packages and models from external sources (PyPI, Hugging Face) during installation.
> - On claude.ai it needs code execution turned on, because it runs FFmpeg and `yt-dlp`.

**Install** (Claude Code)

```
/plugin marketplace add bradautomates/claude-video
/plugin install watch@claude-video
```

Other agents:

```bash
npx skills add bradautomates/claude-video -g
```

On claude.ai: download `watch.skill` from the repository's releases page and upload it as a skill.

**Repository:** [bradautomates/claude-video](https://github.com/bradautomates/claude-video) · MIT

</details>

<details>
<summary><b>Baoyu YouTube Transcript</b>: clean YouTube transcripts</summary>

**Cost:** Free, no API key · **Works with:** Claude Code, Codex, Cursor and others

Downloads YouTube transcripts already organized into full sentences, with chapters, speakers and the cover image.

**What it does:**
- **Input:** a full link, `youtu.be`, Shorts, an embed link or just the video ID.
- **Subtitles:** downloads manual or automatic ones, in several languages by priority order, with an option to translate.
- **Cleanup:** joins the word-by-word fragments YouTube returns into full sentences, spreading the timestamps correctly.
- **Extras:** chapters, speaker identification and the video's cover image.
- **Cache:** keeps the raw data so it can reformat quickly later.

**When to use:** to summarize a video, pull quotes, study a competitor's structure, turn a lecture into notes or feed the text to other skills.

**Evidence:** about 23k installs. Quality score of 89% on Tessl and low risk in the Snyk scan.

**Pairs well with:** [Obsidian Skills](productivity.md), to save the transcript as a note in your vault, and [Humanizer](productivity.md), to rewrite the parts you reuse.

> [!WARNING]
> - **Cookies:** ClawHub flagged the skill as suspicious because of an optional variable, `YOUTUBE_TRANSCRIPT_COOKIES_FROM_BROWSER`, which passes your browser cookies to `yt-dlp`. Do not use that option.
> - **Large pack:** it is part of `baoyu-skills`, which has many other skills. Install only this one, with `--skill`.
> - **Untrusted content:** the transcript is text written by whoever uploaded the video. If it "tells" the agent to do something, the agent should not obey.

**Install**

```bash
npx skills add JimLiu/baoyu-skills --skill baoyu-youtube-transcript
```

**Repository:** [JimLiu/baoyu-skills](https://github.com/JimLiu/baoyu-skills) · MIT

</details>

<details>
<summary><b>YouTube Clipper</b>: captioned clips from long videos</summary>

**Cost:** Free and local · **Works with:** Claude Code, Cursor, Codex, Copilot and others

Turns a long YouTube video into captioned clips, ready for Shorts, Reels and TikTok.

**What it does:** downloads the video and its subtitles, has the AI split it into chapters a few minutes long and lets you choose the segments. It then cuts them, translates the subtitles into a bilingual version, burns them into the video and writes a summary for social media. For each chapter you get the raw cut, the captioned version, the `.srt` file and the Markdown summary.

**When to use:** to cut clips from podcasts, interviews and long lectures.

**Adoption:** about 5k installs and 2.4k stars.

**Requirements:** Python, `yt-dlp` and FFmpeg. The manual installer also installs `pysrt` and `python-dotenv`.

> [!WARNING]
> - **Built for a Chinese audience:** the instructions are in Chinese, the bilingual subtitles are Chinese–English and the summaries target Xiaohongshu, Douyin and WeChat. For Portuguese-language content, [Claude Shorts](video.md) tends to work better.
> - **Rights:** only clip videos you have the right to use.
> - **Copies:** other repositories redistribute versions of it. Install from `op7418`.
> - **No updates:** the repository has not changed since it was published on January 22, 2026.

**Install**

```bash
npx skills add https://github.com/op7418/Youtube-clipper-skill
```

Manual installation:

```bash
git clone https://github.com/op7418/Youtube-clipper-skill.git
cd Youtube-clipper-skill
bash install_as_skill.sh
```

**Repository:** [op7418/Youtube-clipper-skill](https://github.com/op7418/Youtube-clipper-skill) · MIT

</details>

<details>
<summary><b>YouTube Agent Skill</b>: script, title and retention for a channel</summary>

**Cost:** Free, no API key or account · **Works with:** Claude Code, Codex and claude.ai (without the scripts)

Eleven skills to run a YouTube channel: script, title and thumbnail, editing, retention, Shorts and audit.

**Commands:**

| Command | What it does |
|---|---|
| `/yt-script` | Turns an idea into a script: 5 scored hooks from 21 formulas, and the spoken script with retention points marked |
| `/yt-package` | Writes and reviews title and thumbnail as a pair: truncated titles, repeated words and vague terms |
| `/yt-retention` | Reads the retention CSV from YouTube Studio and points to the biggest drop-off and a single change to fix it. With the subtitles (`.srt`), it shows the line spoken at each drop. |
| `/yt-edit` | Builds a timestamped cut list from the transcript: silences, filler words and retakes |
| `/yt-chapters` | Chapters from the transcript, checked against YouTube's rules so they show up |
| `/yt-viral` | What is working in your niche, ranked by how far each video beat its own channel's average |
| `/yt-audit` | Full channel audit, ending in **one** priority fix |

It also has skills for Shorts, weekly planning and replies to comments. All of them read a file with your way of speaking (`~/.claude/youtube/voice.md`). To create it, send Claude three of your videos and ask it to write the file.

**When to use:** if you have or plan to have a channel and want focused tools that check their own output with scripts.

> [!NOTE]
> - **It publishes nothing** and never logs in to your account. Every skill ends with a block to copy and the question "publish or change?".
> - **It does not invent numbers.** If data is missing, it asks you.
> - **Scores are heuristics:** the hook score is a text heuristic, not a performance prediction.
> - The six scripts are plain Python with no dependencies.

> [!WARNING]
> - **New repository,** published in a single commit with no history.
> - **Dependencies between skills:** `yt-retention` and `yt-chapters` use code from `yt-edit`, so install the whole pack.
> - **Audit:** Gen Agent Trust Hub flagged medium risk in `yt-retention`, because the script imports code from another folder and the CSV and subtitles enter the context unfiltered. The script itself does not access the network.

**Install**

```bash
git clone https://github.com/Jakeschincariol/youtube-agent-skill.git
cp -r youtube-agent-skill/skills/yt-* ~/.claude/skills/
```

Or as a plugin in Claude Code:

```
/plugin marketplace add Jakeschincariol/youtube-agent-skill
/plugin install youtube-agent
```

Then open a new Claude Code session.

**Repository:** [Jakeschincariol/youtube-agent-skill](https://github.com/Jakeschincariol/youtube-agent-skill) · MIT

</details>

<details>
<summary><b>YouTube Skills</b>: transcripts, search, channels and playlists</summary>

**Cost:** Free* (100 free credits, then paid credits on TranscriptAPI) · **Works with:** Claude Code, Cursor, Codex, Antigravity, Cline, Hermes Agent, OpenClaw

Skills that let your agent read YouTube transcripts and search videos, channels and playlists through the TranscriptAPI service.

**What it does:** `youtube-full` covers transcripts with timestamps, video and channel search, channel uploads, handle lookup and playlist contents, with documented parameters and examples. Eleven smaller skills split the same features if you want less context.

**When to use:** when you paste a YouTube link, ask for a video summary or quote, or research a topic where videos are the best source.

> [!WARNING]
> Requires an account on TranscriptAPI. On first use the agent asks for your email, registers you, and saves the API key to your shell or agent config. Each request spends a credit, and requests go to that third-party service.

**Install**

```bash
npx skills add ZeroPointRepo/youtube-skills --skill youtube-full
```

**Repository:** [ZeroPointRepo/youtube-skills](https://github.com/ZeroPointRepo/youtube-skills) · MIT

</details>

[← Back to the README](../README.md)
