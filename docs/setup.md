# Setup guide

This describes how to stand up your own instance. It is a reference build:
you will adapt names, folders and credentials to your own accounts.
Never commit real values - see [`../SECURITY.md`](../SECURITY.md) and
[`../.env.example`](../.env.example).

## Prerequisites

- Google Workspace account with Forms, Sheets, Drive, Apps Script, Chat
- A small cloud server (the reference build uses one AWS EC2 instance)
- Docker on the server, for n8n and the worker container
- ffmpeg (or equivalent) inside the worker image
- A Google Gemini API key per team member
- Object storage for job files (reference build: AWS S3)
- A secrets store (reference build: AWS Parameter Store, encrypted)

## 1. Google Workspace layer

1. Create a shared Drive folder with: templates, guides, campaigns,
   the campaign list sheet, and the submission form.
2. Per campaign, create folders: `uploads/`, `review/`, `output/`,
   plus the campaign watermark image and brief document.
3. Build the submission form (submit a video / set up a campaign).
4. Create the Video queue sheet with status and error columns.
5. Create review-sheet and captions-sheet templates (see `examples/`).
6. Create a dedicated service account for file creation, so previews and
   clips are not owned by an individual's account.
7. Install the Apps Script review validator on the review template;
   run it on a 1-minute trigger.

## 2. Server layer

1. Provision one server; install Docker.
2. Run n8n in a container, reachable only through a secure tunnel -
   do not expose it directly to the internet.
3. Run the worker container with download, transcription and render tooling.
4. Create the job-file bucket; one prefix per video ID.
5. Set up the key-registration endpoint (reference build: Lambda behind an
   invite link) writing encrypted keys to the secrets store.

## 3. n8n workflows

Build two scheduled workflows (every 2 minutes):

- **Part 1**: claim queued video -> download/transcribe (poll) ->
  Gemini clip selection -> validate candidates -> previews ->
  review sheet -> Chat alert.
- **Part 2**: claim Review complete video -> build render request ->
  render (poll) -> captions sheet -> Chat alert.

Both need a failure path: mark the video `Failed` with the reason and
alert Chat. Keep credentials in n8n's credential store / environment,
never in workflow JSON that you export or commit. **Exported workflow
JSON must be scrubbed before sharing** - node parameters can contain
folder IDs, webhook URLs and sheet IDs.

## 4. Campaign profile

Each campaign is configuration, not code. See
[`../schemas/campaign-profile.schema.json`](../schemas/campaign-profile.schema.json)
and [`../examples/campaign-profile.example.json`](../examples/campaign-profile.example.json):
topic, min/max clip length, commentary on/off, spliced hooks on/off,
on-screen card on/off, title/caption styles, watermark position,
brief document link.

## 5. Prompt

Use [`../prompts/clip-selection-prompt.md`](../prompts/clip-selection-prompt.md)
as the template. Replace the `{{...}}` placeholders with your campaign
profile fields, brief text and timestamped transcript. Validate the model's
JSON against [`../schemas/clip-candidate.schema.json`](../schemas/clip-candidate.schema.json)
before building previews; reject or repair malformed output, never pass it
straight to rendering.

## 6. Go-live checks

- [ ] Submit a test video end to end; watch every status change.
- [ ] Confirm a failed review (blank decision, bad trim) is blocked with a
      clear message, and never reaches rendering.
- [ ] Confirm failure alerts fire (e.g. revoke a test API key).
- [ ] Confirm no secret appears in sheets, workflow exports, or this repo.
- [ ] Confirm source-video rights and campaign brief rules before posting
      anything publicly; credit the source in description and on screen.
