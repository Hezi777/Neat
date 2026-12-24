<h1 align="center">Neat</h1>

<p align="center">
  A native macOS app that turns saved TikTok and Threads posts into clean folders on your disk.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Swift_6-F05138?style=for-the-badge&logo=swift&logoColor=white" alt="Swift 6">
  <img src="https://img.shields.io/badge/SwiftUI-0A84FF?style=for-the-badge&logo=swift&logoColor=white" alt="SwiftUI">
  <img src="https://img.shields.io/badge/macOS_26+-000000?style=for-the-badge&logo=apple&logoColor=white" alt="macOS 26+">
</p>

<p align="center">
  <a href="#getting-started">Getting started</a> ·
  <a href="DESIGN_SPEC.md">Design spec</a> ·
  <a href="PLAN.md">Roadmap</a>
</p>

You save posts and never see them again. Paste the links into Neat and each post becomes a folder you own: the media, a transcript, the text that was on screen, and a short list of the tools and links it recommended.

## Features

- **Paste anything.** Single links, short share links or whole TikTok collections. Duplicates are skipped.
- **On-device transcription** with WhisperKit, including mixed Hebrew and English.
- **On-screen text.** In tech posts the substance is usually typed on the screen, so every frame is read, not just the audio.
- **Resource extraction.** Tools, repos and links are pulled out, and you can send each one to Notion with a click.
- **Safe to re-run.** Finished work is never redone, and dead links are remembered.

## Output

```
~/Neat/
  ledger.json
  items/
    tiktok-7381234567890/
      item.json        url, author, caption, type, stage state
      transcript.txt
      onscreen.txt
      resources.json   what the post recommended
      media/           originals, full resolution
      frames/          keyframes, slides or post images
```

Threads posts also get a `body.txt` with the post text.

## Getting started

You need macOS 26, Xcode 26, [XcodeGen](https://github.com/yonaskolb/XcodeGen), `yt-dlp` and `ffmpeg`.

```bash
brew install xcodegen yt-dlp ffmpeg
git clone https://github.com/Hezi777/Neat.git
cd Neat
make gen     # generate the Xcode project
make run     # build and launch
```

Importing a TikTok collection uses your signed-in TikTok session in Chrome, so macOS may ask to allow access to its cookies.

| Command | Description |
|---|---|
| `make test` | Run the module tests. No Xcode needed |
| `make build` | Build the app |
| `make dmg` | Build an installer into `release/<version>/` |
| `make clean` | Remove generated files |

<details>
<summary>Use it from the terminal</summary>

Run the whole pipeline into a scratch folder:

```bash
cd Packages/NeatKit && swift build
.build/debug/neat-cli /tmp/neat-scratch "https://www.tiktok.com/@user/video/123"
```

Check a collection without downloading any media:

```bash
.build/debug/neat-cli /tmp/neat-scratch --intake-only "<TikTok collection or share URL>"
```

</details>

## Configuration

Downloading, transcription and on-screen text need no keys. Each key adds one optional part:

| Key | What it adds |
|---|---|
| `GROQ_API_KEY` | Resource extraction |
| `NOTION_TOKEN`, `NOTION_RESOURCES_DB_ID` | Sending resources to a Notion database |
| `ANTHROPIC_API_KEY` | A second reading of frames that on-device OCR couldn't handle |

Add them in the app, which stores them in Keychain, or copy `.env.example` to `~/Neat/.env`. A dotfile is plain text on disk, so Keychain is the safer choice.

The Notion database needs exactly these properties: `Name` (title), `URL` (url), `Status` (select), `Category` (multi-select) and `Description` (rich text).

## How it works

Every post runs through four stages: **fetch**, **transcribe**, **onscreen** and **extract**. Each stage records its own version, so improving one re-runs only that stage across the library.

The modules form one Swift package with a one-way dependency graph:

```
NeatUI → NeatPipeline → NeatAdapters → NeatCore
```

Neat deliberately doesn't organize, tag or search. It writes plain folders and stops, and any other tool can take it from there.

## Tech stack

| Layer | Technology |
|---|---|
| App | Swift 6, SwiftUI |
| Media | yt-dlp, ffmpeg |
| Transcription | WhisperKit (`large-v3` turbo), on-device |
| On-screen text | Apple Vision, with an optional Anthropic fallback |
| Extraction | Groq (optional) |
| Build | XcodeGen, Swift Package Manager |

## Status

Version 0.1.0, with 151 passing tests. Four paths are written but have never run against the live service: Groq extraction, the Notion push, the Anthropic OCR fallback, and TikTok photo slideshows.
