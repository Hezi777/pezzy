<h1 align="center">Pezzy</h1>

<p align="center">
  A streaming app that writes its own subtitles, transcribed on your machine while you watch.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js_16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js 16">
  <img src="https://img.shields.io/badge/React_19-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React 19">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/whisper.cpp-local-412991?style=for-the-badge" alt="whisper.cpp: local">
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite">
</p>

<p align="center">
  <a href="docs/ARCHITECTURE.md">Architecture</a> ·
  <a href="docs/SECURITY.md">Security</a> ·
  <a href="docs/PRD.md">Product notes</a>
</p>

![Pezzy's player showing a subtitle that Whisper generated from the audio, with a status pill reading "Transcribing, 5:26 ahead of playback"](docs/screenshots/06-whisper-subtitles.webp)

Dub scripts are rewritten to fit mouth movements, so the subtitles made for the original audio never match the dub. Re-timing can't fix that. Pezzy transcribes the audio that is actually playing.

It runs whisper.cpp locally, in chunks, so the first lines show up within seconds and the rest streams in ahead of playback. There is no API key and no cost per episode.

## Features

- **Live local subtitles** for the audio track you're hearing, streamed to the player as each chunk finishes.
- **Translation** into eight languages with the timing kept. Optional, through Groq.
- **Saved tracks.** A finished subtitle track is stored as WebVTT and loads instantly next time.
- **Custom player** with quality and subtitle menus, keyboard shortcuts, sub/dub switching, intro skip and resume.
- **A real security boundary.** The browser only gets short-lived tokens, never an upstream URL, and every server-side fetch passes an egress guard.
- **Fast catalog.** About 750 titles compiled into one file, with no third-party calls while you browse.

| Home | Subtitle menu |
|---|---|
| ![Pezzy's home screen with a hero title and poster rows](docs/screenshots/02-hub.jpg) | ![The Subtitles menu while transcription is running](docs/screenshots/07-subtitle-menu.webp) |

## Quick start

You need Node.js 24. It runs from a fresh clone with no keys and no configuration.

```bash
git clone https://github.com/Hezi777/pezzy.git
cd pezzy
npm install
npm run dev
```

Open <http://localhost:3000>. The demo source plays Creative Commons films and public test streams.

### Turn on subtitles

Install whisper.cpp, ffmpeg and a model of about 570 MB:

```bash
brew install whisper-cpp ffmpeg
mkdir -p ~/.cache/whisper
curl -L -o ~/.cache/whisper/ggml-large-v3-turbo-q5_0.bin \
  https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-large-v3-turbo-q5_0.bin
```

On Windows with an NVIDIA card, put `ffmpeg` on your PATH, download `whisper-cli.exe` from the [whisper.cpp releases](https://github.com/ggml-org/whisper.cpp/releases), and point `WHISPER_BIN` at it.

Then try it:

1. Pick a profile and open <http://localhost:3000/watch/16498?season=5&episode=1>. It plays Tears of Steel, the demo film with spoken English.
2. In the player settings, set Audio to **English · Dub**.
3. In the Subtitles menu, choose **Generate multilingual subtitles**.

<details>
<summary>Optional settings (<code>.env.local</code>)</summary>

| Variable | Purpose |
|---|---|
| `GROQ_API_KEY` | Translation, the Ask Pezzy chat and prompt rows. Server only |
| `GROQ_TRANSLATION_MODEL` | Defaults to `openai/gpt-oss-120b` |
| `GROQ_CHAT_MODEL` | Defaults to `openai/gpt-oss-120b` |
| `WHISPER_BIN` | Path to `whisper-cli` if it isn't on your PATH |
| `WHISPER_MODEL` | Path to a different ggml model |

</details>

## How it works

![Pezzy architecture: the player calls Next.js route handlers, a media proxy and egress guard fetch the streams, and the subtitle pipeline runs ffmpeg and whisper.cpp locally and streams cues back](docs/pezzy-architecture.svg)

| Piece | Code |
|---|---|
| Transcription: ffmpeg, then whisper.cpp in 15 and 60 second chunks | [`asr.ts`](src/lib/asr.ts) |
| Cue streaming over server-sent events | [`generate/route.ts`](src/app/api/subtitles/generate/route.ts) |
| Token proxy and HLS playlist rewriting | [`anime-proxy.ts`](src/lib/anime-proxy.ts) |
| Egress guard: DNS answers, redirects and sockets checked against private ranges | [`safe-fetch.ts`](src/lib/safe-fetch.ts) |
| The interface any video source implements | [`stream-resolver.ts`](src/lib/stream-resolver.ts) |

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS 4, Three.js |
| Player | hls.js with custom controls |
| Speech to text | whisper.cpp with the `large-v3-turbo` model, ffmpeg |
| Translation | Groq (optional) |
| Storage | Node's built-in SQLite, WebVTT files on disk |

## Content and rights

**Pezzy ships no anime and holds no anime rights.** The catalog is metadata from AniList, Kitsu and TMDB, and artwork belongs to its owners. The only playback source in this repo serves Big Buck Bunny and Tears of Steel (© Blender Foundation, CC BY 3.0) and public Mux and Apple test streams.

To use other content, implement `StreamResolver` for a source you have rights to and register it in [`anime.ts`](src/lib/anime.ts).

## Status

A working prototype. There is no test suite yet, so `npm run build` and `npm run lint` are the checks. Avatar generation is a stub, and accounts, remote storage and a licensed video stack are not built.

Built by [Hen](https://github.com/Hezi777) and [Perry](https://github.com/perrys21).
