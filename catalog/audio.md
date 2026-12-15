# 🔊 Audio

Sound effects, soundtracks and audio mixing.

| Name | Type | What it does | Good for | Install | Cost |
|---|---|---|---|---|---|
| [Earshot](https://github.com/Leonxlnx/earshot) | CLI | Sound effects from text | sound effects, games, video, ui | `pip install "earshot @ git+https://github.com/Leonxlnx/earshot"` | Free |
| [Real SFX](https://github.com/Leonxlnx/earshot) | Skill | Realistic soundtracks | video soundtracks, audio mixing | — | Free |

`*` in the Cost column means optional paid parts or restrictions, explained in the entry's notes below.

## Details

The full notes for each entry, in the same order as the table.

<details>
<summary><b>Earshot</b>: sound effects from text</summary>

**Cost:** Free and local, CPU only

Gives the agent "ears": it creates sound effects from text and describes audio files.

**What it does:** uses a catalog of 922 sounds (many learned from public-domain recordings), builds sounds that are missing and describes any audio file. It has ready-made sets for UI, games and film. The sounds it generates are yours, including for commercial use.

**When to use:** when a website, app, game or video needs sound effects, or for the agent to assess a piece of audio.

> [!WARNING]
> - Sound quality was judged only by the author, without a blind test.
> - To "listen" to files, it downloads about 1.1 GB of models.
> - Install from GitHub: `earshot` on PyPI is a different project.

**Install**

```bash
pip install "earshot @ git+https://github.com/Leonxlnx/earshot"
npx skills add Leonxlnx/earshot
```

**Repository:** [Leonxlnx/earshot](https://github.com/Leonxlnx/earshot) · MIT

</details>

<details>
<summary><b>Real SFX (real-sound)</b>: realistic soundtracks</summary>

**Cost:** Free

Realistic soundtracks for videos made with code, built from real licensed recordings. It ships inside Earshot.

**What it does:** search with license checks, music editing, mixing, mastering, credits and merging with the video.

**When to use:** to give motion and explainer videos professional sound.

**Install:** included with `npx skills add Leonxlnx/earshot`.

**Repository:** [Leonxlnx/earshot](https://github.com/Leonxlnx/earshot) (`skills/real-sound`) · MIT

</details>

[← Back to the README](../README.md)
