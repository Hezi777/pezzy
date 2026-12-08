<a id="readme-top"></a>

<h1 align="center">
  <b>Pezzy</b>
</h1>

<p align="center">
  A streaming front end that writes its own subtitles: it transcribes whatever audio is playing with whisper.cpp on your machine, in chunks, so the first lines appear within seconds.
</p>

<p align="center">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js_16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" />
  <img alt="React" src="https://img.shields.io/badge/React_19-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" />
  <img alt="whisper.cpp" src="https://img.shields.io/badge/whisper.cpp-412991?style=for-the-badge&logo=openai&logoColor=white" />
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" />
</p>

<p align="center">
  <a href="#about">About</a> &nbsp;|&nbsp;
  <a href="#architecture">Architecture</a> &nbsp;|&nbsp;
  <a href="#features">Features</a> &nbsp;|&nbsp;
  <a href="#tech-stack">Tech Stack</a> &nbsp;|&nbsp;
  <a href="#getting-started">Getting Started</a> &nbsp;|&nbsp;
  <a href="#content-and-rights">Content</a> &nbsp;|&nbsp;
  <a href="#status">Status</a>
</p>

---

![Pezzy's player showing a subtitle line that Whisper generated from the audio, with a status pill reading "Transcribing, 5:26 ahead of playback"](docs/screenshots/06-whisper-subtitles.webp)

---

## About

A dub is not a read-aloud of the sub. Dub scripts are rewritten to fit the mouth movements, so the subtitle track that comes with the sub does not match the words in the dub audio. No amount of re-timing fixes that. The only correct fix is to transcribe the audio that is actually playing.

Pezzy does that. When you ask for subtitles, the server fetches the episode's audio, converts it with ffmpeg, and runs whisper.cpp on your own machine. There is no API key and no per-episode cost for the transcription. Audio is handled in chunks (15 seconds first, then 60 seconds), and each cue is streamed to the player as soon as its chunk is done, so lines show up while the rest is still being processed. Finished tracks are saved to disk and served instantly the next time.

Around that sits a streaming front end built the way a real one has to be: a catalog that is a build artifact, a custom player, and a hard security boundary between the app and whatever serves the media. Playback in this repo uses only Creative Commons films and public test streams (see [Content and rights](#content-and-rights)).

![The player's Subtitles menu while transcription is running: a status line reading "Transcribing audio, generated through 4:18", and an "English (from dub audio)" track](docs/screenshots/07-subtitle-menu.webp)

---

## Architecture

![Pezzy architecture: the browser talks to the Next.js app, whose player calls route handlers. The StreamResolver, media proxy and safe-fetch egress guard fetch public test streams. The subtitle pipeline runs ffmpeg and whisper.cpp on your machine and streams cues back, then translates through Groq and caches the tracks. SQLite holds profiles and progress.](docs/pezzy-architecture.svg)

The diagram's source is [docs/pezzy-architecture.excalidraw](docs/pezzy-architecture.excalidraw): open it at [excalidraw.com](https://excalidraw.com) to edit it, then export it again as `docs/pezzy-architecture.svg` (with "Embed scene" off). The whisper.cpp tile uses the OpenAI logo because the model is OpenAI's Whisper; whisper.cpp itself is a separate C/C++ port.

More detail: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) (module map), [docs/SECURITY.md](docs/SECURITY.md) (threat model), [docs/PRD.md](docs/PRD.md) (product thinking and open decisions).

---

## Features

| Area | What it does |
|---|---|
| Local Whisper subtitles | Transcribes the audio track that is playing (English for a dub, Japanese for the original) with whisper.cpp. No API key, no per-episode cost. [`asr.ts`](src/lib/asr.ts) |
| Cues in seconds | Chunked work (15 s, then 60 s) and cues streamed over server-sent events, so subtitles appear while the rest is still running. [`generate/route.ts`](src/app/api/subtitles/generate/route.ts) |
| Translation | Eight subtitle languages (English, Hebrew, Spanish, French, German, Portuguese, Japanese, Arabic). Translation keeps the timing and goes through Groq, so it needs `GROQ_API_KEY`. Without a key, the transcription still works. [`subtitle-translation.ts`](src/lib/subtitle-translation.ts) |
| Cached tracks | Every episode, audio and language track is saved once as WebVTT under `.pezzy/subtitles` and served from disk after that. [`subtitle-store.ts`](src/lib/subtitle-store.ts) |
| Cost and load limits | Eight generations per hour per profile, one active job per episode. Translation language order is a per-profile setting. |
| Custom player | Own controls, quality and subtitle menus, keyboard shortcuts, HLS and progressive playback, sub/dub switching, intro skip (AniSkip), resume from progress. [`video-player.tsx`](src/components/ui/video-player.tsx) |
| Media proxy | The browser only gets opaque, short-lived tokens, never an upstream URL. HLS manifests are rewritten recursively so segments, keys and audio tracks come back through the same boundary. [`anime-proxy.ts`](src/lib/anime-proxy.ts) |
| Egress guard | Every server-side fetch goes through [`safe-fetch.ts`](src/lib/safe-fetch.ts): scheme and host checks, DNS answers checked against private ranges, each redirect re-checked, socket pinned to the verified address. Reasoning in [docs/SECURITY.md](docs/SECURITY.md). |
| Pluggable source | Playback sits behind the [`StreamResolver`](src/lib/stream-resolver.ts) interface. Nothing else in the app knows where a stream came from. |
| Catalog snapshot | `npm run catalog` compiles about 750 franchises from AniList, Kitsu and TMDB into one file served from memory. No third-party calls on the request path. [`build-catalog.mjs`](scripts/build-catalog.mjs) |
| Profiles | Local profiles, My List, watch progress and playback settings in SQLite (`.pezzy/pezzy.db`). |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 16 (App Router, Turbopack), React 19, TypeScript, Tailwind CSS 4, motion, Three.js (react-three-fiber, drei, postprocessing) |
| Player | hls.js, custom controls |
| Server | Next.js Route Handlers under `src/app/api`, Node.js 24, undici for pinned-socket fetches |
| Speech to text | whisper.cpp (`whisper-cli`) with the `ggml-large-v3-turbo-q5_0` model, ffmpeg for audio conversion |
| Translation | Groq API, `openai/gpt-oss-120b` by default (optional) |
| Persistence | Node's built-in SQLite (`node:sqlite`), WebVTT files on disk. No ORM, no daemon, no Docker |
| Fonts | Satoshi (self-hosted), Assistant via `next/font` for Hebrew |

---

## Getting Started

You need Node.js 24 (the app uses the built-in `node:sqlite`) and npm.

```bash
git clone https://github.com/Hezi777/pezzy.git
cd pezzy
npm install
npm run dev     # http://localhost:3000
```

It runs from a fresh clone with no keys and no configuration. The demo source plays real multi-rendition HLS streams, so the proxy, the playlist rewriter, the quality menu and resume-watching all run against real data.

| Command | What it does |
|---|---|
| `npm run dev` | Dev server |
| `npm run build` | Production build |
| `npm run lint` | ESLint |
| `npm run catalog` | Rebuild the catalog snapshot (network, about 10 minutes, optional `TMDB_API_KEY` and `FANART_API_KEY` for title logos) |

There is no test suite yet. `npm run build` and `npm run lint` are the checks.

### Subtitle generation

Subtitles need two programs and one model file on your machine.

**macOS**

```bash
brew install whisper-cpp ffmpeg
mkdir -p ~/.cache/whisper
curl -L -o ~/.cache/whisper/ggml-large-v3-turbo-q5_0.bin \
  https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-large-v3-turbo-q5_0.bin
```

**Windows (NVIDIA)**: put `ffmpeg` on your PATH, download a `whisper-cli.exe` build from the [whisper.cpp releases](https://github.com/ggml-org/whisper.cpp/releases), and set `WHISPER_BIN` to its path.

The model is about 570 MB. The app looks for it in `~/.cache/whisper` (the large-v3-turbo files, then `ggml-base.bin`) and uses whisper.cpp's Metal backend on Apple Silicon or CUDA on NVIDIA.

Then, to try it:

1. Open `http://localhost:3000`, pick a profile, and open the demo page for Tears of Steel, the one demo film with spoken English: `http://localhost:3000/watch/16498?season=5&episode=1`. Which film plays is chosen from the title and episode number, so other episodes play other demo films.
2. In the player's settings (gear) set Audio to **English · Dub**. This makes Whisper transcribe English. (Sub mode transcribes Japanese.)
3. Open the Subtitles menu and choose **Generate multilingual subtitles**.

Optional settings, in `.env.local`:

| Variable | Purpose |
|---|---|
| `GROQ_API_KEY` | Enables translation into the other seven languages. Also used by the Ask Pezzy chat and prompt rows. Server only, never sent to the browser. |
| `GROQ_TRANSLATION_MODEL` | Translation model. Default `openai/gpt-oss-120b`. |
| `GROQ_CHAT_MODEL` | Chat and prompt-row model. Default `openai/gpt-oss-120b`. |
| `WHISPER_BIN` | Path to `whisper-cli` if it is not on your PATH. |
| `WHISPER_MODEL` | Path to a different ggml model file. |

---

## Content and rights

**Pezzy ships no anime and holds no anime rights.** The catalog is metadata (titles, synopses, episode lists, artwork references) from AniList's public API, Kitsu and TMDB. Playback is abstracted behind an interface with a demo implementation.

The bundled [`OpenMovieResolver`](src/lib/resolvers/open-movie-resolver.ts) is the only source in the repo. It serves:

| Title | Source |
|---|---|
| Big Buck Bunny | © Blender Foundation, CC BY 3.0 |
| Tears of Steel | © Blender Foundation, CC BY 3.0 |
| Mux and Apple HLS examples | public test streams |

Cover art in the catalog snapshot references AniList's CDN and remains the property of the respective rights holders.

To run Pezzy with real content, implement `StreamResolver` against a source you have rights to (object storage you control, or a licensed partner) and add it to the `resolvers` array in [`anime.ts`](src/lib/anime.ts). Everything downstream, including the security boundary and the subtitle pipeline, applies unchanged.

---

## Project Structure

```
src/
  app/              pages and Route Handlers (api/subtitles, api/anime, api/catalog, ...)
  components/ui/    video-player.tsx and the rest of the UI
  lib/
    asr.ts                    whisper.cpp + ffmpeg pipeline
    subtitle-translation.ts   Groq translation, timing preserved
    subtitle-store.ts         WebVTT cache on disk
    stream-resolver.ts        the source interface
    resolvers/                OpenMovieResolver (Creative Commons demo)
    anime-proxy.ts            token proxy and HLS rewriter
    safe-fetch.ts             egress guard
    db.ts                     SQLite migrations and queries
scripts/            build-catalog.mjs (catalog snapshot)
docs/               PRD, architecture, security, diagram, screenshots
```

---

## Status

A working prototype, not a product. Built by [Hen](https://github.com/Hezi777) and [Perry](https://github.com/perrys21). Perry owns the remaining LLM features and the choice of translation model ([docs/AI-ARCHITECTURE.md](docs/AI-ARCHITECTURE.md)).

| Part | State |
|---|---|
| Whisper transcription, streaming cues, track cache | Built and wired to the player |
| Translation | Built, uses Groq, needs `GROQ_API_KEY`. No quality evals yet |
| Player, proxy, egress guard, `StreamResolver`, catalog snapshot, profiles | Built |
| Ask Pezzy chat and conversational rows | Call Groq when `GROQ_API_KEY` is set (`src/lib/reco/llm.ts`) and fall back to rule-based ranking without it |
| Avatar from a selfie (`POST /api/avatar`) | Stub. No image model is connected |
| `POST /api/subtitles` | Old stub, kept for reference. The player uses `/api/subtitles/generate` |
| Auth, remote persistence, licensed video stack (CDN, DRM, transcoding) | Not built. See "Stack gaps" in the PRD |
| Tests | None |

<p align="right">(<a href="#readme-top">back to top</a>)</p>
