# ReelyAI

A web app for turning uploaded images and video clips into short portrait reels with AI narration and optional background music. Flask handles the interface, Redis queues generation jobs, and an RQ worker builds the final video with FFmpeg.

## Features

- Upload and arrange images, GIFs, and videos
- Generate and preview speech with ElevenLabs
- Add AI-generated background music from a text prompt
- Track background jobs and browse finished reels in a gallery
- Export 1080 × 1920 videos

## Architecture

```mermaid
flowchart LR
    A[Browser] --> B[Flask app]
    B --> C[Uploads and metadata]
    B --> D[Redis queue]
    D --> E[RQ worker]
    E --> F[ElevenLabs speech and music]
    E --> G[FFmpeg processing]
    G --> H[Generated reel]
    H --> B
```

## Run locally

**Requirements:** Docker, Docker Compose, and an ElevenLabs API key with access to the features used by this app.

```bash
git clone https://github.com/brindhas110404/reelyai.git
cd reelyai
printf 'ELEVENLABS_API_KEY=your_key_here\n' > .env
docker compose up --build
```

Open <http://localhost:8000>. The Compose setup starts Flask, Redis, and a worker. The `.env` file, uploads, and rendered reels are excluded from Git.

## Project layout

| Path | Purpose |
|---|---|
| `main.py` and `templates/` | Web routes and pages |
| `tasks.py`, `worker.py`, `queue_config.py` | Background job processing |
| `generate_process.py` | Timeline and FFmpeg video pipeline |
| `text_to_audio.py` | Narration and music generation |
| `static/css/`, `static/img/` | Interface assets |
| `docker-compose.yml`, `Dockerfile` | Local container setup |

Generated reels and uploaded media remain local. Demo media is omitted from this source repository.
