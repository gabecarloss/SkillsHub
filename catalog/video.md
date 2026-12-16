# 🎬 Video

Video made with code, editing, clips for Shorts, motion graphics and video ads.

| Name | Type | What it does | Good for | Install | Cost |
|---|---|---|---|---|---|
| [Remotion Skills](https://github.com/remotion-dev/skills) | Skill | Video with React | video, react, remotion | `npx skills add remotion-dev/skills` | Free* |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | Skill | Video with HTML | video, html, gsap | `npx skills add heygen-com/hyperframes` | Free* |
| [Lemo-Opuscar](https://github.com/lemomo-ai/lemo-opuscar) | Skill | Short films made only with code, in dozens of styles | video, short films, canvas, webgl | `claude plugin marketplace add lemomo-ai/lemo-opuscar` | Free |
| [FFmpeg Skill](https://github.com/kajisho5/ffmpeg-skill) | Skill | Local editing with FFmpeg | video editing, ffmpeg, captions | `npx ffmpeg-skill` | Free |
| [Claude Shorts](https://github.com/AgriciDaniel/claude-shorts) | Skill | Clips from long videos | video clips, shorts, podcasts | `git clone https://github.com/AgriciDaniel/claude-shorts.git` | Free* |
| [explainroo](https://github.com/vincentsch/explainroo) | CLI | Narrated explainer videos | explainer videos, tutorials, demos | — | Free* |
| [Ghost Editor](https://github.com/kurbaitaev/ghost-editor) | Skill | Talking-head reels (Mac) | video, reels, talking head, mac | `git clone https://github.com/kurbaitaev/ghost-editor ~/.claude/skills/ghost-editor` | Free* |
| [motion-video-kit](https://github.com/echris6/motion-video-kit) | Skill | Commercials for businesses | video ads, gsap, three.js | `git clone https://github.com/echris6/motion-video-kit.git` | Free* |
| [Motion Skills](https://github.com/iart-ai/motion-skills) | Skill | Packs by type of video | video, reels, ads, data animation | `npx skills add iart-ai/data-animation-skills` | Free* |
| [Awesome Claude Video Skills](https://github.com/zhuyansen/awesome-claude-video-skills) | Skill | Index of video skills | video skills, discovery | — | Free |
| [Motion Graphics Skills](https://github.com/charlie947/motion-graphics-skills) | Skill | Launch videos, charts and Reels built in code | motion graphics, video, charts | `npx skills add charlie947/motion-graphics-skills` | Free |
| [Drama Skills](https://github.com/zenstory-ai/drama-skills) | Skill | AI short dramas from idea to final cut | video, short dramas, scripts | `npx skills add zenstory-ai/drama-skills -y -g` | Free* |
| [Hypit](https://github.com/hypit-ai/hypit) | Skill | Clone or author videos as an agent workflow | video, short-form, captions, b-roll | `npx skills add hypit-ai/hypit -g` | Free* |
| [brag](https://github.com/latent-spaces/brag) | Skill | Turns your project into a short launch video | launch video, web apps, share copy | `npx skills add https://github.com/latent-spaces/brag --skill brag` | Free |
| [OpenMotion](https://github.com/nexu-io/openmotion) | Skill | Recreate a reference video as editable motion graphics | video recreation, mp4, brand kit | `npx skills add nexu-io/openmotion --skill openmotion` | Free* |
| [Agent Video Toolkit](https://github.com/digitalsamba/agent-video-toolkit) | Skill | Script, voice, music and render videos with your agent | video, remotion, voiceover, music | `git clone https://github.com/digitalsamba/agent-video-toolkit.git` | Free* |
| [MiniMax H3 Prompt Writing](https://github.com/MiniMax-AI/MiniMax-H3) | Skill | Structured prompts for MiniMax H3 video generation | minimax h3, video prompts, keyframes | `npx skills add https://github.com/MiniMax-AI/MiniMax-H3 --skill h3-prompt-writing` | Free* |
| [video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft) | Skill | Editable product promo videos from real pages in Remotion | remotion, product promos, beat sync, sfx | `npx skills add Vincentwei1021/video-shotcraft` | Free |
| [Huashu Motion](https://github.com/alchaincyf/huashu-motion) | Skill | Launch films you edit by pointing at frames | launch video, motion graphics, gsap | `npx skills add alchaincyf/huashu-motion` | Free |
| [Popost](https://github.com/PopostAI/popost) | Skill | Remake viral videos and image posts from a link | social video, carousels, ffmpeg | `npm install -g popost && popost install` | Free* |

`*` in the Cost column means optional paid parts or restrictions, explained in the entry's notes below.

## Details

The full notes for each entry, in the same order as the table.

> [!TIP]
> For video made with code, pick a base, **Remotion** or **HyperFrames**, and try the other skills on top of it.

<details>
<summary><b>Remotion Skills</b>: video with React</summary>

**Cost:** Free* (paid license for companies above a certain size)

The official skills for Remotion, a React video framework.

**What it does:** teaches the agent to create projects, animate, make captions and animated maps, open the preview, render and look up the current documentation.

**When to use:** in any Remotion project. If in doubt, start with `/remotion-best-practices`.

> [!NOTE]
> Use is free, but the repository declares no license, so the text cannot be copied. Remotion itself is free for individuals and small teams; companies above a certain size pay for a license.

**Install**

```bash
npx skills add remotion-dev/skills
# or, inside a Remotion project:
npx remotion skills add
```

**Repository:** [remotion-dev/skills](https://github.com/remotion-dev/skills)

</details>

<details>
<summary><b>HyperFrames</b>: video with HTML</summary>

**Cost:** Free* (ready-made templates and copying a reference video need a paid account)

HeyGen's framework that turns HTML, CSS and animations into MP4. It is the alternative to Remotion with no charge for companies.

**What it does:** the skills teach the agent to plan, compose, animate (GSAP, Lottie, Three.js and others), check and render. Extras cover narration, transcription, background removal and website → video.

**When to use:** as the base for videos made with code.

**Requirements:** Node 22+ and FFmpeg

> [!NOTE]
> Rendering, checking and measuring are free and local. Downloading ready-made templates and copying a reference video need a paid account.

**Install** (use with `/hyperframes`)

```bash
npx skills add heygen-com/hyperframes
```

**Repository:** [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) · Apache-2.0

</details>

<details>
<summary><b>Lemo-Opuscar</b>: short films made only with code</summary>

**Cost:** Free, no paid services · **Works with:** Claude Code (plugin); in other agents, copy `plugin/skills/lemo-opuscar/` into the skills folder

The agent directs, draws, scores, mixes and renders a whole short film in code, in dozens of film styles.

**What it does:** styles include oil painting, watercolor, ukiyo-e, satellite briefing, exploded product view, documentary and others. Every frame is drawn with Canvas and WebGL, the original score uses a free sample library and the narration uses a local voice. It uses no video generation model and no stock images. The "Evidence Films" styles work with real material, with every number measured or sourced.

**When to use:** for short films, music clips, documentary or data videos with a striking look. Ask for the film and name the style, or type `/lemo-opuscar:lemo-opuscar` on its own to open a guided menu. You can adapt a style to your brand (saved in `~/lemo-my-styles/`).

**Requirements:** Node 20+, FFmpeg and Python 3.11+ (or uv)

> [!WARNING]
> - The styles were calibrated for Claude Opus 5.5 and may come out differently with other models.
> - It does not edit or convert videos you already have.
> - On first use it downloads the library to `~/lemo-opuscar`.

**Install** (Claude Code)

```bash
claude plugin marketplace add lemomo-ai/lemo-opuscar
claude plugin install lemo-opuscar@lemolab
```

**Repository:** [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) · MIT

</details>

<details>
<summary><b>FFmpeg Skill</b>: local editing with FFmpeg</summary>

**Cost:** Free and local, no API key or account · **Works with:** Claude Code, Cursor, Codex

A local FFmpeg video editor that analyzes, edits and checks the result.

**What it does:** cuts, animated captions (including karaoke style) and formats for Shorts, Reels and similar.

**When to use:** for video and audio editing or conversion without the cloud.

**Install**

```bash
npx ffmpeg-skill
npx ffmpeg-skill doctor   # checks FFmpeg
```

**Repository:** [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) · MIT

</details>

<details>
<summary><b>Claude Shorts</b>: clips from long videos</summary>

**Cost:** Free* (renders with Remotion, so the same license rule for companies applies)

Turns long videos into vertical shorts.

**What it does:** transcribes, scores the best segments (hook, coherence, emotion, value, payoff), asks which ones you want and exports them with animated captions for YouTube Shorts, TikTok or Reels.

**When to use:** to cut clips from podcasts, talks and livestreams. For a comparison with YouTube Clipper, see [Pick one, not both](../README.md#pick-one-not-both).

**Requirements:** FFmpeg, Python 3.10+, Node 18+. An NVIDIA GPU is recommended. On Windows, WSL only.

**Install** (use with `/shorts`)

```bash
git clone https://github.com/AgriciDaniel/claude-shorts.git
cd claude-shorts
bash setup.sh
bash install.sh
```

**Repository:** [AgriciDaniel/claude-shorts](https://github.com/AgriciDaniel/claude-shorts) · MIT

</details>

<details>
<summary><b>explainroo</b>: narrated explainer videos</summary>

**Cost:** Free and local (ElevenLabs voices, AI clips and automatic publishing are paid and optional)

The agent writes the script and the scenes, and explainroo renders a narrated explainer video as MP4.

**What it does:** the voice (Kokoro) and word timing (Whisper) run on your computer. It has several visual styles, sizes for each social network, captions and product demos with a cursor.

**When to use:** for tutorials, technical explanations, product demos and short narrated videos.

**Requirements:** tested on Linux. Mac and Windows have had less testing.

**Install:** tell the agent:

> use explainroo: run `npx --yes explainroo docs` and follow what it shows

**Repository:** [vincentsch/explainroo](https://github.com/vincentsch/explainroo) · MIT

</details>

<details>
<summary><b>Ghost Editor</b>: talking-head reels (Mac)</summary>

**Cost:** Free* · **Works with:** Mac with Apple Silicon only

Turns raw recordings of you talking to the camera into vertical reels.

**What it does:** captions that do not cover your face, B-roll and motion graphics. You pick a one-word style (clean, pop, cinematic, kinetic...). It runs on top of HyperFrames.

**When to use:** for talking-head reels on Instagram, TikTok or Shorts.

**Requirements:** a Mac with Apple Silicon (not tested on Linux) and about 4 GB of free space

> [!NOTE]
> The code is free. Narration in one of the styles uses a paid service. The B-roll check uses a Gemini key on the free tier, and the frames are sent to Google.

**Install**

```bash
git clone https://github.com/kurbaitaev/ghost-editor ~/.claude/skills/ghost-editor
bash ~/.claude/skills/ghost-editor/scripts/doctor.sh
```

**Repository:** [kurbaitaev/ghost-editor](https://github.com/kurbaitaev/ghost-editor) · MIT

</details>

<details>
<summary><b>motion-video-kit</b>: commercials for businesses</summary>

**Cost:** Free (paid model-generated assets are optional)

"Launch video" style commercials for real businesses.

**What it does:** combines AI images, HTML/GSAP motion and Three.js, with an independent critique loop, quality rules and sound design. AI images must be labeled.

**When to use:** for promotional and corporate videos.

**Requirements:** FFmpeg. Optional: Node 22+ and HyperFrames.

**Install**

```bash
git clone https://github.com/echris6/motion-video-kit.git
cp -r motion-video-kit/business-motion-film ~/.claude/skills/
```

**Repository:** [echris6/motion-video-kit](https://github.com/echris6/motion-video-kit) · MIT

</details>

<details>
<summary><b>Motion Skills</b>: packs by type of video</summary>

**Cost:** Mostly free

Video packs organized by audience.

**What it does:** packs for TikTok/Reels, YouTube, e-commerce, ads, data animation, explainers, motion design, kinetic typography, WebGL and others.

**When to use:** when you want a ready-made pack for a specific kind of video. Install only what you need.

> [!NOTE]
> Packs that depend on a paid service are not free: talking avatar, model-generated illustration and AI music.

**Install**

```bash
npx skills add iart-ai/<pack>
# example:
npx skills add iart-ai/data-animation-skills
```

**Repository:** [iart-ai/motion-skills](https://github.com/iart-ai/motion-skills) · MIT

</details>

<details>
<summary><b>Awesome Claude Video Skills</b>: index of video skills</summary>

**Cost:** Free

An index of open-source video skills and kits for agents, with a test ranking that compares the results.

**When to use:** to discover and compare video skills. It installs nothing. Of its 641 entries, 118 depend on a paid service.

**Repository:** [zhuyansen/awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills)

</details>

<details>
<summary><b>Motion Graphics Skills</b>: launch videos and charts built in code</summary>

**Cost:** Free · **Works with:** Claude Code, Codex

A pack of 15 skills that build motion graphics as code and render them to MP4.

**What it does:** brand-intake writes brand.md and MOTION.md so every other skill follows your colors and type. Other skills build launch videos, animated charts, Vox-style explainers and looping effects, then export vertical Reels with an ffprobe check before upload.

**When to use:** when you want a launch video, an animated chart or a Reel made by the agent without After Effects. Run brand-intake first.

> [!WARNING]
> Rendering to MP4 uses ffmpeg or HyperFrames on your machine. The skills tell the agent to ask before installing anything. The repository is about three months old.

**Install**

```bash
npx skills add charlie947/motion-graphics-skills
```

**Repository:** [charlie947/motion-graphics-skills](https://github.com/charlie947/motion-graphics-skills) · MIT

</details>

<details>
<summary><b>Drama Skills</b>: AI short dramas from idea to final cut</summary>

**Cost:** Free* (generation services you connect are billed by their providers) · **Works with:** Claude Code, Codex, Antigravity and other agents that support Agent Skills

Twelve skills that cover AI short dramas and motion comics, from a novel or an idea to a finished video.

**What it does:** analyzes a source novel, writes episode scripts, builds visual settings, and writes storyboards plus image and video prompts. It previews generation batches for your confirmation before producing them, then writes an edit list and cuts the final video. Work is kept in plain Markdown files, with scripts that check cross-document references.

**When to use:** when you produce short dramas or motion comics and want one pipeline for the script, shots, prompts and edit, or when you only need one stage such as writing an episode or reviewing a script.

> [!WARNING]
> This is a niche toolkit. The helper scripts run Python 3.9 or later on your machine, and the edit and breakdown skills need ffmpeg. The local automation scripts expect the standard Chinese project structure and file names, although the writing guidance works in any language. Generation calls external services only after you confirm the preview, and those services may charge you.

**Install**

```bash
npx skills add zenstory-ai/drama-skills -y -g
```

**Repository:** [zenstory-ai/drama-skills](https://github.com/zenstory-ai/drama-skills) · MIT

</details>

<details>
<summary><b>Hypit</b>: clone or author videos as an agent workflow</summary>

**Cost:** Free* (the tool is free, but model and hosting services have their own charges) · **Works with:** Claude Code, Codex and other Agent Skills hosts

A skill that makes your agent the director of a video: it studies a reference or a brief and builds the video as a workflow.

**What it does:** the agent watches a reference video, reads its speech and frames, then recreates the structure for new words, footage, captions, B-roll and effects, all tied to words instead of seconds. It can also write a video from a description or a template. A workflow can run on captions, motion graphics and code-rendered visuals alone, without a generation model.

**When to use:** when you want a video built from a reference or a brief, or several variants of one video.

> [!WARNING]
> On first use the agent checks for the Hypit executable and helps install it, which runs a published npm package without provenance. Image, video and audio generation use paid third-party model services. The repository is new and its license is Apache-2.0 with extra conditions, so read the LICENSE file. The README's view-count promises are marketing and cannot be verified.

**Install**

```bash
npx skills add hypit-ai/hypit -g
```

**Repository:** [hypit-ai/hypit](https://github.com/hypit-ai/hypit) · Apache-2.0 with conditions

</details>

<details>
<summary><b>brag</b>: a launch video made from your project</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, Cursor, Copilot, Gemini CLI, opencode, Google Antigravity

A skill that reads your project and renders a short launch video with music, motion and share copy.

**What it does:** inspects the code, plans a concept and storyboard, then builds and renders the video. Options cover tone, format (landscape, vertical or square), duration, music, sound effects and title, and voiceover is opt-in. The output folder holds the plan, a composition brief, share copy and `brag.mp4`. On newer Claude models it switches to the lighter `brag-slim` skill, and `--full` keeps the Hyperframes workflow.

**When to use:** after you ship a site or app and want a 15 to 25 second clip to post, by saying "let's /brag".

> [!WARNING]
> Needs Node.js 22 or newer, FFmpeg on your PATH and the Hyperframes CLI through npx, and the agent runs these tools on your machine. The bundled music is licensed CC BY 4.0, so credit it if you publish the video.

**Install**

```bash
npx skills add https://github.com/latent-spaces/brag --skill brag
```

**Repository:** [latent-spaces/brag](https://github.com/latent-spaces/brag) · MIT

</details>

<details>
<summary><b>OpenMotion</b>: recreate a reference video as editable motion graphics</summary>

**Cost:** Free* · **Works with:** Claude Code, Codex, WorkBuddy and other agents

An open-source agentic video studio that rebuilds a reference video with your own brand kit and exports an MP4.

**What it does:** your agent breaks down the reference video, rebuilds its shots and transitions in HTML, and generates missing assets. Timing is editable in a Studio timeline, and Motion.md files describe shot order, timing and transitions. Companion skills cover production, media, templates and design.

**When to use:** when you want to remake a video or social clip with your own brand and copy, or start a video from a template.

> [!WARNING]
> The skill connects your agent to a hosted MCP service through OAuth, so it needs a sign-in and sends project data to that service. Image, video, music and voice generation use your own provider API keys, which may cost money. Running from source also needs Node.js, Chrome or Chromium and FFmpeg. The repository owner is not a verified organization, and the repository bundles many third-party design skills in its library folder.

**Install**

```bash
npx skills add nexu-io/openmotion --skill openmotion
```

Then ask your agent: Use OpenMotion to connect Cloud MCP, then help me make a video.

**Repository:** [nexu-io/openmotion](https://github.com/nexu-io/openmotion) · Apache-2.0

</details>

<details>
<summary><b>Agent Video Toolkit</b>: script, voice, music and render videos</summary>

**Cost:** Free* (cloud GPU usage on your own account) · **Works with:** Claude Code, Codex, OpenCode

A toolkit that lets your agent script, voice, score and render a video.

**What it does:** provides templates (sprint reviews, product demos, release notes, tutorials, vertical explainers), skills for Remotion, voice, music, image and video models and Blender, and tools for voiceover, music, captions and publishing. AI voice, image and music models run on your own cloud GPU account. Slash commands such as `/setup` and `/video` walk you through configuration and project creation.

**When to use:** when you want finished videos made from a template or a sentence, such as product demos, release notes or Shorts.

> [!WARNING]
> Runs Python and Node tools on your machine and deploys models to your own cloud GPU account (Modal or RunPod), which you pay for. The README reports $0.33 for its 90-second sample video. Needs Node.js 22+, and uv is recommended. The README and setup command mention uv's curl-to-shell installer as an optional step, and the tools decode base64 results returned by the GPU endpoints.

**Install**

```bash
git clone https://github.com/digitalsamba/agent-video-toolkit.git
cd agent-video-toolkit
uv sync
claude
```

**Repository:** [digitalsamba/agent-video-toolkit](https://github.com/digitalsamba/agent-video-toolkit) · MIT

</details>

<details>
<summary><b>MiniMax H3 Prompt Writing</b>: prompts for MiniMax H3 video generation</summary>

**Cost:** Free* (generating video with MiniMax H3 is a separate service) · **Works with:** Claude Code, Codex, Cursor and any agent that reads SKILL.md files

A skill that rewrites video requests into the structured prompt formats the MiniMax H3 model expects.

**What it does:** picks the input mode (text, first frame, first and last frame, last frame, or full reference), then follows the matching guide with the required field names, section order, reference labels and timing notation.

**When to use:** when you write prompts for MiniMax H3 video generation, including keyframes and reference images, video or audio.

> [!WARNING]
> Useful only if you generate video with MiniMax H3, through its API or apps. The repository is mainly the model release; the other eight skills in it need the MiniMax Hub agent and are not portable. The repository has no license file.

**Install**

```bash
npx skills add https://github.com/MiniMax-AI/MiniMax-H3 --skill h3-prompt-writing
```

**Repository:** [MiniMax-AI/MiniMax-H3](https://github.com/MiniMax-AI/MiniMax-H3)

</details>

<details>
<summary><b>video-shotcraft</b>: product promo videos built with Remotion</summary>

**Cost:** Free · **Works with:** Claude Code, Codex

A skill that makes editable product promo videos from your own pages, using a library of shot recipes.

**What it does:** captures real pages, picks shots from 124 recipe cards, storyboards the film, animates it in Remotion, syncs cuts to the beat, adds sound design, checks frames and delivers an MP4. It can also export a JianYing draft and add or replace sound effects in an existing video.

**When to use:** when you say "make a promo for my product", or want a single motion effect from the shot library.

> [!WARNING]
> Runs local dev servers, a headless browser, Remotion and ffmpeg on your machine, and the optional Motion Workbench has its own npm install script. The README carries sponsor ads, and the scan flagged a key-like string in package-lock.json.

**Install**

```bash
npx skills add Vincentwei1021/video-shotcraft
```

**Repository:** [Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft) · Apache-2.0

</details>

<details>
<summary><b>Huashu Motion</b>: launch films from your agent, edited by pointing</summary>

**Cost:** Free · **Works with:** Claude Code, Codex, WorkBuddy, Grok Bot, Muse, Dots

A skill and CLI that has your agent build a product launch film as HTML and GSAP code, with its own soundtrack.

**What it does:** reads your product, shows three directions, writes the film, composes music locally and opens an editor in your browser. You click a frame, type the change, and the agent edits only that spot. It renders to MP4 and checks the result.

**When to use:** when you want a launch video, explainer or motion-graphics overlay for a product and want to revise it frame by frame.

> [!WARNING]
> Runs a local CLI on your machine. It needs Node 22+, Chrome, Chromium or Edge, and FFmpeg. Optional sample packs and narration voices are downloaded on first use. Tested on macOS only so far, and Codex's sandbox blocks the local preview until you approve it.

**Install**

```bash
npx skills add alchaincyf/huashu-motion
```

**Repository:** [alchaincyf/huashu-motion](https://github.com/alchaincyf/huashu-motion) · MIT

</details>

<details>
<summary><b>Popost</b>: remake viral videos and image posts from a link</summary>

**Cost:** Free* · **Works with:** Codex, Claude Code and other agents that support skills and command-line tools

A skill with an npm installer that rebuilds a viral video or image post from a social link as an editable project.

**What it does:** reads a link from TikTok, Instagram, YouTube, X, Xiaohongshu, Douyin and other platforms, or local media, and analyzes its style, structure and hook. It then produces a new video or carousel with your content, using one of 200+ templates or the reference as a starting point. The output opens in an editable canvas, so you can keep changing a post without regenerating it.

**When to use:** when you want to adapt a short-form video or carousel to your own topic or product. Send your agent a reference link and a short brief.

> [!WARNING]
> It installs a global npm package and the standard install updates itself in the background (turn this off with POPOST_NO_AUTO_UPDATE=1). It needs Node.js 20.19 or later, and video work also needs FFmpeg and Chrome or Chromium. Popost is free, but image, video and speech generation use hosted models or your own API keys, and your agent has its own fees. The license is not a standard SPDX license, so read the LICENSE file before commercial use. The repository was created in November 2026, so it is new.

**Install**

```bash
npm install -g popost && popost install
```

**Repository:** [PopostAI/popost](https://github.com/PopostAI/popost)

</details>

[← Back to the README](../README.md)
