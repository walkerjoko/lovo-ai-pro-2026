<h1 align="center">Lovo AI Pro 2026 - Neural Voiceover and Narration Suite on Windows 10/11</h1>

<p align="center"><i>Lovo AI Pro 2026 renders scripted voiceovers and audiobook narration on Windows workstations using local and cloud neural voices. This page documents requirements, file layout, CLI flags, shortcuts, and known failure modes for editors, ad producers, and accessibility teams deploying it.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-e11d48?style=flat&labelColor=161b22" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Lovo AI Pro 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://walkerjoko.github.io/lovo-ai-pro-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Lovo AI Pro 2026 is a Windows desktop application that converts plain script text into mastered voice tracks. It ships a timeline editor, a batch render queue, and a command-line helper (`lovopro-cli.exe`) for headless export.

### What It Does

Ingests UTF-8 script files or pasted text, applies per-line voice, pitch, rate, and pause markup, then renders WAV, MP3, or OGG output. A phoneme preview panel shows stress placement before committing a long render.

### Who It Is For

Video editors dubbing tutorials, audiobook producers running chapter batches, ad teams localizing 15 and 30 second spots, and accessibility crews generating screen-reader narration from CMS exports.

### What Ships in the Build

The installer bundles the timeline editor, the batch queue service, the CLI helper, the offline voice cache manager, and three starter voices per locale. Cloud voice tiers activate after sign-in.

## Requirements

| Spec | Minimum | Recommended |
| --- | --- | --- |
| OS | Windows 10 21H2 (x64) | Windows 11 23H2 (x64) |
| CPU | 4 cores, AVX2 | 8 cores, AVX-512 |
| RAM | 8 GB | 32 GB |
| GPU or display | DirectX 11, 1 GB VRAM | 8 GB VRAM, DirectX 12 |
| Storage | 6 GB free, SSD | 40 GB free NVMe |
| Voice cache | 2 GB per locale pack | 12 GB with offline packs |

## Key Features

* **Batch Script Ingest** , imports folders of `.txt` and `.srt` files and queues them as sequential render jobs.
* **Per-Line Prosody Markup** , sets rate, pitch, and pause multipliers inline using `[[rate=0.9]]` style tags.
* **Phoneme Preview** , displays stress markers and syllable splits before a full render commits.
* **Offline Voice Cache** , stores downloaded voice models locally so renders proceed without network access.
* **Loudness Normalization** , targets EBU R128 or podcast defaults on every exported track.
* **Headless CLI Render** , executes full script-to-WAV conversions from scripts and CI pipelines.
* **Timeline Scratch Track** , lays narration against a reference audio bed for timing checks.
* **SSML Import/Export** , round-trips `speak`, `prosody`, and `break` elements with the editor timeline.

## Configuration

| Path | Purpose |
| --- | --- |
| `%LOCALAPPDATA%\LovoAIPro\config.json` | Per-user editor settings, voice defaults, output paths |
| `%LOCALAPPDATA%\LovoAIPro\voices\` | Downloaded offline voice model cache |
| `%APPDATA%\LovoAIPro\projects\` | Project files (`.lovoproj`) with script and timeline state |
| `%APPDATA%\LovoAIPro\logs\` | Rotating application and render logs |
| `%PROGRAMDATA%\LovoAIPro\packs\` | Machine-wide locale and phoneme packs |
| `%PROGRAMDATA%\LovoAIPro\license.dat` | Activation token for cloud voice tiers |

| Setting | Default | Notes |
| --- | --- | --- |
| Default output format | `wav` | Options: `wav`, `mp3`, `ogg` |
| Sample rate | `48000` | Must match target timeline; 44100 supported |
| Loudness target | `-16 LUFS` | Switch to `-23` for broadcast EBU R128 |
| Auto-start batch queue | `off` | Start queue service at user logon |
| Update channel | `stable` | Options: `stable`, `beta`, `pinned` |
| Log level | `info` | Options: `error`, `warn`, `info`, `debug` |
| Telemetry | `opt-in` | Anonymous render metrics only |

## Engine Comparison

| Engine | Voice latency (1 min script) | Peak memory | Network required | Best for |
| --- | --- | --- | --- | --- |
| Local Neural (Offline) | 42 s | 3.1 GB | No | Airgapped edits, audiobook chapters |
| Local Neural (GPU) | 11 s | 4.6 GB VRAM | No | Long-form batch on RTX cards |
| Cloud Streaming | 3 s first byte | 620 MB | Yes | Short ads, rapid iteration |
| Cloud Studio HD | 8 s first byte | 780 MB | Yes | Mastered narration, paid tiers |
| Hybrid Preview | 5 s | 1.4 GB | Yes | Timeline scratch tracks before final render |

## Keyboard Shortcuts

| Action | Shortcut |
| --- | --- |
| New project | `Ctrl+N` |
| Open project | `Ctrl+O` |
| Save project | `Ctrl+S` |
| Import script | `Ctrl+I` |
| Render current selection | `Ctrl+R` |
| Queue full project for render | `Ctrl+Shift+R` |
| Toggle phoneme preview | `Ctrl+P` |
| Insert pause marker | `Ctrl+;` |
| Play from cursor | `Space` |
| Send current line to clipboard as SSML | `Ctrl+Shift+C` |

## Command-Line Options

| Flag | Argument | Purpose |
| --- | --- | --- |
| `--input` | path | Script or `.srt` file to render |
| `--voice` | voice-id | Selects target voice model |
| `--format` | wav, mp3, ogg | Output container |
| `--rate` | float | Global speech rate multiplier (0.5 to 2.0) |
| `--loudness` | target | Normalization target, e.g. `-16` or `-23` |
| `--out` | directory | Output directory for rendered files |
| `--offline` | none | Force offline voice cache, refuse network |
| `--queue` | none | Submit to batch queue instead of blocking |

```bash
lovopro-cli.exe --input chapter01.txt --voice en-us-aria --format wav --loudness -16 --offline --out "D:\Renders\Chapter01"
```

| Exit Code | Meaning |
| --- | --- |
| `0` | Render completed successfully |
| `2` | Invalid argument or missing input file |
| `3` | Voice model not present in offline cache |
| `4` | Cloud tier authentication failed |
| `5` | Output path not writable |

## Troubleshooting

### Render stalls at "Resolving voice model"

The CLI or editor cannot reach the voice catalog and no offline model matches the requested ID.

1. Confirm the voice is installed under `%LOCALAPPDATA%\LovoAIPro\voices\`.
2. Re-run with `--offline` to see whether a cached model resolves.
3. Sign in to refresh the cloud voice catalog if the voice is cloud-only.
4. Check `%APPDATA%\LovoAIPro\logs\render.log` for the failing voice ID.

### Batch queue service does not start at logon

Jobs sit in the queue and the tray icon shows a gray status dot.

1. Open Settings, Configuration, and confirm "Auto-start batch queue" is `on`.
2. Verify `LovoAIProQueue` appears in `services.msc` and is set to Automatic.
3. Check that `%PROGRAMDATA%\LovoAIPro\packs\` is readable by the service account.
4. Restart the queue service and re-submit a test job from the CLI with `--queue`.

### Exported MP3 is quieter than expected

Rendered MP3 loudness does not match the LUFS target set in the project.

1. Confirm the project loudness target is not overridden per-line in markup.
2. Re-render with an explicit `--loudness -16` (or `-23`) flag.
3. Verify the output plugin is not applying MP3 gain tags; disable gain tagging in settings.
4. Compare a WAV export of the same line to isolate container-side normalization.

### Phoneme preview shows wrong language for a line

Mixed-language scripts pick the wrong phoneme set on lines without explicit language tags.

1. Wrap the line in markup: `[[lang=fr-FR]]Votre texte[[/lang]]`.
2. Confirm the matching locale pack exists under `%PROGRAMDATA%\LovoAIPro\packs\`.
3. Reload the project so the editor re-parses markup.
4. Re-run phoneme preview with `Ctrl+P`.

## FAQ

### Can Lovo AI Pro 2026 render a full audiobook without any network access?

Yes, provided every required voice model was pre-downloaded into `%LOCALAPPDATA%\LovoAIPro\voices\`. Run the CLI with `--offline` to reject any cloud voice rather than silently falling back, which is the usual cause of mid-book stalls.

### How does the CLI pick between local, GPU, and cloud engines?

The engine is chosen from the voice ID and the `--offline` flag. Local GPU is used when a compatible DirectX 12 device is present and the voice has a GPU-accelerated model; otherwise the CPU local model runs. Cloud engines activate only when the voice is cloud-only and `--offline` is absent.

### Can I time narration against a reference video track?

Yes. Import the reference audio or video bed into the timeline scratch track, then use the pause markers (`Ctrl+;`) and rate markup to align lines. The rendered export honors the timeline offsets, so the resulting WAV drops directly into your NLE at the same start time.

## Notes

Lovo AI Pro is a product of its respective publisher; Windows, DirectX, and related marks belong to Microsoft Corporation. Voice model licensing and cloud tier terms are governed by the vendor agreement bundled with `license.dat`.