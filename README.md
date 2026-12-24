<p align="center"><img src="docs/images/cover.png" alt="B-roll Library" width="100%" /></p>

# B-roll Library

![Codex skill](https://img.shields.io/badge/Codex%20skill-245B79?style=flat-square) ![Local library](https://img.shields.io/badge/Local%20library-594495?style=flat-square) ![Video editing](https://img.shields.io/badge/Video%20editing-106554?style=flat-square)

Already found the perfect shot for an earlier edit? This Codex skill looks through your saved footage before it checks PlayPhrase or Clip Cafe. It records where each new clip came from so you can find it again.

[Install](#installation) · [Try a search](#usage) · [Library records](#library-records) · [Skill instructions](SKILL.md)

## How it works

| Step | What Codex checks |
| --- | --- |
| 01 / Describe the shot | What should happen on screen? How long is the gap? Is the cut vertical or horizontal? |
| 02 / Search locally | Match filenames and index entries, then inspect the clips for framing and action. |
| 03 / Fill a gap | Check the two approved sources. Match the source ID or file hash before saving another copy. |
| 04 / Reuse | Record the source and permissions. Keep the original in `B-rolls` when the editor needs a proxy. |

## Footage sources

| Source | Website |
| --- | --- |
| PlayPhrase | [pk.playphrase.me](https://pk.playphrase.me/) |
| Clip Cafe | [clip.cafe](https://clip.cafe/) |

When the library has no suitable footage, the skill uses these two sources. If a clip is unavailable or a site cannot be accessed, Codex explains the gap and asks before expanding the sources or making a purchase.

## Installation

Copy this repository into a folder named `b-roll-library` inside your Codex skills directory. The default location is `~/.codex/skills`; use your configured `CODEX_HOME/skills` directory if you have one.

For a default Windows setup, run this in PowerShell:

```powershell
git clone https://github.com/techdev-haris/b-roll-library.git "$env:USERPROFILE\.codex\skills\b-roll-library"
```

On macOS or Linux with the default Codex directory:

```sh
git clone https://github.com/techdev-haris/b-roll-library.git "$HOME/.codex/skills/b-roll-library"
```

Start a new Codex session. The installed folder should contain `SKILL.md` and `agents/openai.yaml` directly under `b-roll-library/`.

## First-time setup

Choose one persistent `B-rolls` folder and tell Codex its location. The skill creates the folder on the first download. Keep personal paths in your installed copy of `SKILL.md`. If you update the skill, check the local setting before you replace that file.

## Usage

Try a search that only reads your library:

```text
Use $b-roll-library to find a two-second close-up of a train leaving a station.
The edit is vertical. Search my saved footage only and show me the best match.
```

For a missing shot:

```text
Use $b-roll-library for the gap at 00:12. I need a person opening a notebook.
Check my library first. If the shot is missing, show me source links and
usage terms from PlayPhrase or Clip Cafe before downloading anything.
```

Roman Urdu example:

```text
Is video mein jahan zarurat ho B-roll add karo. Pehle meri saved
library check karo; suitable clip na mile to PlayPhrase ya Clip Cafe
se download karke usi B-rolls folder mein save karo.
```

## Library records

Codex maintains a lightweight index inside the footage library with:

| Detail | Purpose |
| --- | --- |
| Relative filename | Locate the saved video |
| Source page and asset ID, when available | Trace the clip and avoid duplicate downloads |
| Subject and action keywords | Find footage for later projects |
| Duration, dimensions, and orientation | Match footage to the edit |
| Available license or attribution details | Preserve source context |

The index format can suit the tools available in the session. Existing clips remain searchable even when the index needs rebuilding.

## Requirements and scope

This repository contains skill instructions and Codex interface metadata. Searching websites, downloading footage, inspecting media, and editing videos use the tools and access available in your Codex session. A bundled downloader or video editor is not included.

Downloads follow the websites' supported methods and access requirements. Movie and television footage may carry copyright restrictions; check the permissions for your intended use. This skill does not grant rights to third-party footage.

## Repository guide

| File | Role |
| --- | --- |
| [SKILL.md](SKILL.md) | Sourcing workflow, approved sources, and library settings |
| [agents/openai.yaml](agents/openai.yaml) | Skill display name and interface description |

## Contributing

[Describe a missed match or propose a workflow change](CONTRIBUTING.md). Use sample filenames and leave personal storage locations out of the report.
