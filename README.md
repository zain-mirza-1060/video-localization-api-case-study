# Video Localization Platform Backend API

> A REST API backend for a video localization platform that turns uploaded or linked media into transcripts, translations, subtitles and dubbed audio.

**Period:** Aug 2022 – Nov 2026 · **Role:** Backend Engineer · **Team:** Product engineering team

## Overview

Localizing video for new audiences normally means stitching together transcription, translation, subtitle authoring and voice dubbing by hand. This system is the backend of a platform that automates that pipeline. Customers bring media in, choose target languages, and receive subtitles and dubbed audio tracks. They can review and edit the results along the way.

The service accepts media through direct-to-storage uploads or video links. It manages the full lifecycle of each video: transcripts, translations, speaker mapping, glossaries, subtitle files and dubbed output. Heavy processing is delegated to queue-driven workers and external machine-learning and text-to-speech providers. Usage is metered with a credit-based model.

## My contribution

- Built REST endpoints and queue-driven workers for transcription, translation, subtitles and dubbing
- Implemented presigned and multipart uploads, plus credit checks and rate limiting as route decorators
- Set up zero-downtime blue/green deploys with GitHub Actions, rollback scripts and pytest tests

## Architecture

The system is a monolithic REST API with background queue workers. A Python web application runs in two identical containers (blue and green) behind a reverse proxy. Metadata lives in a SQL database, media lives in object storage, and long-running jobs flow through message queues to polling worker threads that call external ML, speech and language-model services.

```mermaid
flowchart LR
    subgraph sg1["Client"]
        n_client["Web client / API consumers"]
    end
    subgraph sg2["Backend"]
        n_api["REST API (blue/green containers)"]
        n_workers["Queue polling worker threads"]
    end
    subgraph sg3["Data"]
        n_db[("SQL database")]
        n_s3[("Object storage")]
        n_sqs[/"Message queues"/]
    end
    subgraph sg4["Infrastructure"]
        n_nginx["Reverse proxy"]
    end
    subgraph sg5["External services"]
        n_ml{{"External ML / TTS / LLM services"}}
        n_sentry{{"Error monitoring and chat alerts"}}
    end
    n_client -->|HTTPS requests| n_nginx
    n_nginx -->|proxy to active container colour| n_api
    n_api -->|read/write metadata| n_db
    n_api -->|presigned uploads, media| n_s3
    n_api -->|enqueue jobs| n_sqs
    n_sqs -->|poll messages| n_workers
    n_workers -->|transcribe, translate, dub| n_ml
    n_api -->|errors and alerts| n_sentry
```

### How it works

1. Clients call versioned REST endpoints through the reverse proxy, which routes to whichever container colour is currently active.
2. For uploads, the API issues presigned (including multipart) storage URLs so large media goes straight to object storage rather than through the app.
3. The API records metadata in the database and enqueues processing jobs.
4. Worker threads started with the application poll the queues. They invoke transcription, translation and dubbing services and write results back.
5. Users can then fetch or edit transcripts, subtitles and speaker mappings, and retrieve processed or watermarked video.
6. Errors are reported to a monitoring service, and operational alerts are sent to a team chat channel.

## Key capabilities

**Media ingestion and management**
- Presigned and multipart direct-to-storage uploads, plus video links as a source
- Video create/read/update/delete, listing, metadata and processing endpoints

**Language pipeline**
- Transcript creation, segment editing and segment splitting
- Translation into many languages
- Subtitle file generation and delivery
- Custom term glossaries and language-model-backed text services

**Voice and dubbing**
- Speaker mapping and speaker reference audio management
- Speech synthesis through multiple text-to-speech providers and an ML service for dubbed audio

**Media processing**
- Video processing, watermarking and streaming preparation with FFmpeg

**Platform services**
- Credit-based usage checks, subscription plans, transactions and payment integration
- Player analytics event collection
- Document handling endpoints
- Rate limiting on API routes

**Operations**
- Zero-downtime blue/green deployments with rollback and status scripts
- Error monitoring, structured logging and chat alerts

## Engineering highlights

- **Queue-driven asynchronous processing:** long-running ML and media jobs are decoupled from request handling through message queues and background polling workers, with separate queues for processing and streaming.
- **Direct-to-storage uploads:** presigned and multipart uploads keep large files off the application servers.
- **Cross-cutting concerns as decorators and middleware:** credit checks and rate limiting are applied declaratively to routes.
- **Layered structure:** views, services, models and database access are kept separate, with versioned routes.
- **Multi-provider integration:** several speech and language providers sit behind service abstractions.
- **Zero-downtime delivery:** CI/CD through GitHub Actions deploys to the idle container colour. A reverse proxy switches traffic over, and scripts handle rollback and status checks.
- **Observability:** error tracking, structured logging and chat alerts.
- **Testing:** automated tests with pytest.

## Tech stack

| Layer | Technology |
|---|---|
| Language | Python |
| Web framework | FastAPI |
| App server | Gunicorn with Uvicorn workers |
| Rate limiting | SlowAPI |
| Storage | AWS S3 |
| Queues | AWS SQS |
| Cloud SDKs | boto3 / aiobotocore |
| Media processing | FFmpeg |
| AI / language | OpenAI |
| Text-to-speech | ElevenLabs, PlayHT |
| Payments | Stripe |
| Monitoring | Sentry, Slack API |
| Containers / proxy | Docker, Docker Compose, Nginx |
| CI/CD | GitHub Actions |
| Testing | pytest |

## About this repository

The source code for this system is proprietary and is not included here; this repository contains only this case study.
