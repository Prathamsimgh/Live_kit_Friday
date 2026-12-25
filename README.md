# Live_kit_Friday

open-source low-latency AI voice + vision assistant. think jarvis, but yours — runs on your own infra, streams audio in and out with sub-second turnaround.

## stack

- **LiveKit** — realtime audio/video transport (SFU), handles the duplex voice channel
- **Gemini API** — the brain: speech-to-text, reasoning, vision input
- **Python** — agent glue, tooling, business logic
- **Docker** — ships the agent as one container

## architecture

```
mic/speaker ──▶ LiveKit room ──▶ voice agent (python)
                                   │ stt → gemini → tts
                                   ▼
                              LiveKit room ──▶ speaker
```

audio never touches disk: raw PCM frames go straight through the pipeline.
vision frames are attached as multimodal input alongside the audio stream.

## roadmap

- [ ] wake-word detection, hands-free start
- [ ] local fallback stt for offline mode
- [ ] function calling: calendar, music, home automation
- [ ] mobile client

## prerequisites

- Python 3.11+
- A LiveKit server (self-hosted or LiveKit Cloud) — the agent connects
  to a room, it does not host the SFU itself
- A Gemini API key for speech-to-text, reasoning, and vision
- Docker, for the containerised agent setup

Copy `.env.example` to `.env` and fill in the keys before running.

## configuration

All settings come from environment variables — copy `.env.example` to
`.env` and fill them in:

| Variable | What it is |
| --- | --- |
| `LIVEKIT_URL` | LiveKit server URL (self-hosted or LiveKit Cloud) |
| `LIVEKIT_API_KEY` / `LIVEKIT_API_SECRET` | LiveKit credentials for joining rooms |
| `GEMINI_API_KEY` | Gemini API key for speech-to-text, reasoning, and vision |
| `ROOM_NAME` | Room the agent joins (default `friday`) |
| `AGENT_IDENTITY` | Identity the agent uses in the room (default `friday-agent`) |

## troubleshooting

- **agent can't join the room** — the agent connects to a LiveKit server,
  it does not host one. Check `LIVEKIT_URL` plus `LIVEKIT_API_KEY` /
  `LIVEKIT_API_SECRET` in `.env`, and that the server is reachable.
- **agent joins but never replies** — check `GEMINI_API_KEY`; speech-to-text,
  reasoning and vision all go through Gemini.
- **agent joins the wrong room, or two agents clash** — check `ROOM_NAME`
  and `AGENT_IDENTITY` (defaults `friday` / `friday-agent`).
- **settings seem ignored** — make sure you copied `.env.example` to `.env`
  and edited the copy; the example file itself is never read.

## local development

```bash
python3 -m venv .venv
source .venv/bin/activate
cp .env.example .env   # fill in your keys first
```

`.env` is git-ignored, so credentials never leave the machine. The agent
itself runs from this repo once the code lands — until then, getting the
environment file right is the only setup step.

## run it

for local testing, bring up a throwaway LiveKit server first:

```bash
docker compose up -d
```

then point the agent at `ws://localhost:7880` with the dev
credentials from `.env.example`. the containerised agent setup
itself is still being ironed out.

## latency budget

the sub-second target only holds if every stage stays lean:

| Stage | Budget |
| --- | --- |
| mic capture + LiveKit publish | ~50 ms |
| speech-to-text | ~200 ms |
| gemini reasoning | ~300 ms |
| text-to-speech | ~200 ms |
| LiveKit playout | ~50 ms |

biggest lever is the reasoning step — keep the prompt short and stream
the reply so TTS starts on the first chunk instead of waiting for the
full response. measure each stage separately before tuning any one of
them.

## ports

the local compose setup exposes the livekit server on:

| Port | Protocol | Used for |
| --- | --- | --- |
| 7880 | tcp | http / websocket signalling — point `LIVEKIT_URL` here |
| 7881 | tcp | webrtc media fallback when udp is blocked |
| 7882 | udp | webrtc media, the normal path for audio/video |

if the agent joins the room but no audio flows, udp 7882 is the first
thing to check — a firewall eating it leaves signalling working and
media silent.

## project layout

| Path | What it is |
| --- | --- |
| `.env.example` | template for the agent's environment variables — copy to `.env` |
| `docker-compose.yml` | throwaway local LiveKit server for development |
| `README.md` | this file: setup, configuration, and troubleshooting |

the agent code lands alongside these as it is written; for now the
repo is the runnable shell — local server plus configuration — that
the agent will plug into.

## security notes

- the dev credentials in `.env.example` (`devkey` / `secret`) are for
  the local throwaway server only — never use them anywhere reachable
  from outside your machine, and never reuse them on LiveKit Cloud.
- real keys live in `.env`, which is git-ignored. if a real key ever
  lands in a commit, rotate it first and clean history second —
  deleting the line does not un-publish it.
- treat `GEMINI_API_KEY` the same way: it is a billing credential,
  not just a login, so a leaked key costs money until it is revoked.
