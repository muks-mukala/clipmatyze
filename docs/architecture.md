# Architecture

## Overview

Google Workspace is the team-facing layer. n8n moves work between Google
and the worker. The worker and supporting services run on one cloud server.

```
+-------------------+        +------------------+        +--------------------+
|  Google Workspace |        |       n8n        |        |  Worker (Docker)   |
|                   |        |                  |        |                    |
|  Form (submit)    |------->|  Part 1 workflow |------->|  download          |
|  Queue sheet      |<------>|  Part 2 workflow |<------>|  transcribe        |
|  Review sheets    |        |  (every 2 min)   |        |  clip selection*   |
|  Captions sheets  |        +------------------+        |  previews          |
|  Drive folders    |                 |                  |  render            |
+-------------------+                 |                  +--------------------+
         ^                            v                           |
         |                   +------------------+                 v
+-------------------+        |  Google Chat     |        +--------------------+
|  Apps Script      |        |  webhook alerts  |        |  Gemini API        |
|  review validator |        +------------------+        |  (per-user keys)   |
|  (every minute)   |                                    +--------------------+
+-------------------+        +------------------+
                             |  AWS             |
                             |  EC2 / S3        |
                             |  Lambda (key     |
                             |  registration)   |
                             |  Parameter Store |
                             |  (encrypted keys)|
                             +------------------+
* clip selection is orchestrated by n8n calling Gemini with the transcript
  and campaign brief; the worker handles media processing.
```

## Components

### Interface - Google Forms + Sheets
- One form: submit a video, or set up a campaign.
- A Video queue sheet: one row per video, with status and failure reason.
- A review sheet per video: one row per suggested clip.
- A captions sheet per finished video: one row per final clip.

### Storage - Google Drive
Each campaign has its own folder set: uploads, review (previews + review
sheet), output (final clips + captions sheet), watermark image, and the
campaign brief / requirements document. The team never needs server access.
Files are created by a dedicated service account, not by a person.

### Orchestration - n8n, two scheduled workflows
Both run every 2 minutes. Most runs find nothing to do and stop.
- **Part 1**: queued video -> review sheet ready.
- **Part 2**: validated review -> finished clips + captions sheet.
Every run is logged; a failed run can be retried from the failed node.

### Processing - worker container (Docker)
Downloads the source, transcribes it, builds previews, renders final clips
(ffmpeg-style pipeline: vertical crop/blur background, banners, word-level
captions, watermark, commentary/music mix, loudness normalisation).

### AI - Google Gemini
Receives the timestamped transcript plus the campaign brief and profile,
returns structured JSON clip candidates. See
[`prompts/clip-selection-prompt.md`](../prompts/clip-selection-prompt.md) and
[`schemas/clip-candidate.schema.json`](../schemas/clip-candidate.schema.json).

### Cloud - AWS
- EC2: runs n8n and the worker. n8n is reached through a secure tunnel and
  is not open to the internet.
- S3: job files per video, keyed by video ID.
- Lambda: registration endpoint where team members register their own
  Gemini key through an invite link.
- Parameter Store: Gemini keys stored encrypted; never held in n8n or sheets.

### Alerts - Google Chat webhook
Tags the submitter when a review is ready, confirms review receipt, announces
finished clips, and alerts the team space on failure. Treat the webhook URL
as a secret: anyone holding it can post to the space. Rotate it if shared.

## Concurrency model

Deliberately serial: one transcription at a time, one render at a time.
This keeps a small server predictable and costs low. The trade-off is queue
latency - a stuck video blocks those behind it until an admin fixes or
resets it. Status and failure reasons are visible in the queue sheet.

## Failure handling

- Any stage failure marks the video `Failed` with the reason, and alerts Chat.
- Common causes: a Gemini key out of quota, no clips inside the campaign's
  length range, a missing watermark image.
- Retries resume from the failed n8n node, so long steps are not repeated.
- The admin watches three places: the queue sheet, n8n Executions, worker logs.
