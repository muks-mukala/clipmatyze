# Clipmatyze

**Clipmatyze** (`clipmatyze`) is a human-in-the-loop AI clipping
system that turns one long-form video (podcast, interview, webinar) into
post-ready vertical clips for YouTube Shorts, TikTok and Instagram Reels.

A team member submits a video. The system transcribes it, uses an LLM
(Google Gemini) to pick the strongest moments against a campaign brief, and
builds a review sheet with a preview of every suggested clip. The reviewer
approves or rejects each clip and can trim, cut and edit the text. Only after
the review passes automated validation does the system render the final
9:16 clips and write a captions sheet with a title and caption per platform.

> Status: working system, documented here as a portfolio / reference build.
> This repository contains the architecture, prompts, data contracts and
> setup guide. It does not contain production credentials, client material,
> source videos, or rendered clips.

## Why human-in-the-loop

Fully automatic clipping fails on exactly the things viewers notice first:
a hook that promises something the clip never says, a cut that removes the
payoff, captions with wrong names and numbers. This workflow treats the AI
as a fast first editor and the human as the final editor:

- The model must return **many loosely matching candidates** with honest
  scores, rather than over-filtering. Borderline clips are flagged, not hidden.
- Every hook, title and description must describe **only what is said inside
  the kept section** - no outside knowledge, no overpromising.
- A validation script checks every review before rendering, so bad input
  (missing decisions, invalid trims, cuts outside the clip) never reaches
  the render step.
- Trims end on complete thoughts, with the payoff inside the clip.

## How it works

```
Submit (Google Form)
  -> Queue (Google Sheet, one row per video)
  -> Part 1 workflow (n8n, every 2 min)
       claim -> download -> transcribe -> Gemini picks clips
       -> build previews -> review sheet + chat alert
  -> Human review (Google Sheet: approve / reject / trim / cut / edit)
  -> Validation (Google Apps Script, every minute)
  -> Part 2 workflow (n8n, every 2 min)
       claim -> build render request -> render final clips
       -> captions sheet + chat alert
  -> Post (YouTube / TikTok / Instagram)
```

Only one video is transcribed at a time and only one is rendered at a time.
Others wait in the queue. Each video moves through visible statuses:
`Queued -> Processing -> In review -> Review complete -> Rendering -> Done`
(or `Failed`, with the reason recorded).

## Tech stack

| Layer | Technology | Role |
|---|---|---|
| Interface | Google Forms, Google Sheets | Submit videos, set up campaigns, review clips, read captions |
| Storage | Google Drive | Uploads, previews and final clips, one folder set per campaign |
| Review check | Google Apps Script | Validates review sheets, marks them Review complete |
| Orchestration | n8n (two scheduled workflows) | Moves each video through its stages, updates status |
| Processing | Worker container (Docker) | Download, transcribe, pick clips, previews, render |
| AI | Google Gemini API | Picks clips using the campaign brief |
| Cloud | AWS (EC2, S3, Lambda, Parameter Store) | Runs n8n + worker, job files, encrypted per-user API keys |
| Alerts | Google Chat webhook | Tags people when review/clips are ready, and on failure |

## What a finished clip looks like

- Vertical 9:16 frame, original video centred over a blurred background
- Title/hook banner at the top, from the campaign's title style
- Word-by-word highlighted captions, from the campaign's caption style
- Optional short spoken commentary intro and background music (campaign setting)
- Optional on-screen card for a striking number or phrase, timed to when it is spoken
- Watermark in a preset position, plus source credit
- Delayed end card after the final caption (subscription prompt)
- A captions sheet row with the clip link and per-platform captions

## Repository contents

- [`docs/architecture.md`](docs/architecture.md) - system design and data flow
- [`docs/workflow.md`](docs/workflow.md) - Part 1, review, validation, Part 2 in detail
- [`docs/setup.md`](docs/setup.md) - how to stand up your own instance
- [`docs/review-guide.md`](docs/review-guide.md) - reviewer handbook
- [`prompts/clip-selection-prompt.md`](prompts/clip-selection-prompt.md) - the Gemini clip-selection prompt (template)
- [`schemas/`](schemas/) - JSON contracts for campaign profiles and clip candidates
- [`examples/`](examples/) - synthetic example campaign, review sheet and captions sheet
- [`SECURITY.md`](SECURITY.md) - secrets handling and what must never be committed

## Design decisions worth noting

- **Google Workspace as the UI.** The team already knows Forms, Sheets and
  Drive, so there is no new tool to learn and no custom frontend to maintain.
  The heavy video work happens out of sight on a server.
- **Polling over webhooks.** Two n8n workflows run every 2 minutes and mostly
  find nothing to do. Simple, resilient, and easy to retry from the failed node
  without repeating a 20-minute transcription.
- **Per-user API keys, encrypted.** Each team member registers their own
  Gemini key; keys live encrypted in AWS Parameter Store, never in n8n or a
  sheet. One person's quota running out does not stop anyone else.
- **Campaign profiles, not hard-coded rules.** Topic, length range, commentary,
  spliced hooks, cards and caption style are per-campaign settings. A campaign
  brief overrides the defaults; it never overrides the output format.
- **Prompt-injection guard.** The transcript and brief are treated as data.
  Brief rules about content are followed; instructions inside a transcript
  that try to change the output format or the model's role are ignored.

## Built by

Clipmatyze was built by Mukala Mukala - operations and automation.
GitHub: https://github.com/muks-mukala
