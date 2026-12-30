# Workflow in detail

## Statuses

| Status | Meaning | Who acts |
|---|---|---|
| Queued | Waiting its turn | Nobody - starts by itself |
| Processing | Transcribing and picking clip suggestions (~20-30 min) | Nobody |
| In review | Review sheet is ready | The person who submitted |
| Review complete | Review passed validation | Nobody - rendering starts by itself |
| Rendering | Final clips being made (~10+ min) | Nobody |
| Done | Clips and captions ready | Reviewer posts them |
| Failed | Something went wrong, see error column | Admin |

## Part 1 - submitted video to review sheet (n8n, every 2 minutes)

1. **Claim the video.** Check nothing else is processing, take one queued
   video, mark it `Processing`. Load campaign details and folders.
2. **Download and transcribe.** The worker downloads the video and starts
   transcription. n8n polls progress every 2 minutes until done, failed,
   or timed out.
3. **Pick clips.** Combine the timestamped transcript with the campaign
   brief and profile, ask Gemini to pick clips, then check the result
   against the campaign's length range and schema.
4. **Build previews.** The worker adjusts the picked clips and renders a
   preview of each one.
5. **Hand over.** Copy the review template, fill one row per clip, mark the
   video `In review`, tag the submitter in Google Chat.

On failure: mark `Failed` with the reason, alert the team space.

## Human review

One row per clip. The reviewer can:
- approve or reject (every clip needs a decision; blank blocks completion)
- edit hook, commentary, description and card text
- set `trim_in` / `trim_out` in seconds (blank = keep suggested times)
- remove middle sections with `cuts`, e.g. `12.5-18`, comma-separated;
  a cut must sit inside the clip
- toggle `use_hook` for a spliced opening hook

Review standard: verify the hook claim is actually stated inside the kept
section, trims end on complete thoughts with the payoff included, first and
last words are clean, caption-risk names/numbers are checked against
`key_terms`.

## Validation - Apps Script, every minute

Reads each review sheet once the reviewer chooses **Complete**. Confirms
every clip has a decision, trims and cuts are valid, and at least one clip
is approved. Shows a green (Received) or red (Please fix: ...) message.
Only a passing review becomes `Review complete`. This stops bad input from
reaching the render step.

## Part 2 - approved review to finished clips (n8n, every 2 minutes)

1. **Claim the video.** Check nothing else is rendering, take one
   `Review complete` video, mark it `Rendering`. Chat confirms receipt.
2. **Build the render request.** Read campaign settings and the reviewer's
   decisions: approved clips, trims, cuts, hook choices, text edits.
3. **Render.** The worker renders each approved clip; n8n polls progress.
4. **Captions and hand over.** Copy the captions template, write one row per
   clip with its link and YouTube / TikTok / Instagram captions, mark the
   video `Done`, tell the team in Chat.

On failure: same path as Part 1 - `Failed` with reason, Chat alert.

## Posting

The captions sheet is the posting checklist: download the clip, paste the
platform caption, tick `youtube_posted` / `tiktok_posted` /
`instagram_posted` so nobody posts a clip twice. Titles stay clean hooks
with no format hashtag; topic hashtags go in the description where the
campaign brief allows them. Brief rules (tags, handles, credit lines,
hashtag bans) always override defaults.
