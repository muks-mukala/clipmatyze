# Reviewer guide

How to submit a video, review your clips and post them.

## How it works

You submit a long video. The system transcribes it, picks the best moments
as short clips and makes a preview of each one. You review the previews,
approve the ones you want and mark the review Complete. It then renders
your approved clips, saves them in Drive and gives you a captions sheet
with a title and a caption for each platform. The team chat tells you at
each step and tags you when something needs you.

Only one video is transcribed at a time and only one is rendered at a time.
If you submit while another video is running, yours waits its turn.

## Step 1 - Submit a video

1. Open the submission form and choose **Submit a video**.
2. Pick the campaign. If its details are not set up yet, ask your manager
   before you submit.
3. Paste the link to the video in Drive.
4. Add an optional note for the reviewer.
5. Submit. Your video appears in the queue as `Queued`.

Your Gemini API key is registered through its own invite link, not in this
form. Register your own key once, before your first video. Never paste a
key into a form, sheet or chat.

## Step 2 - Wait for the review message

Processing takes about 20-30 minutes. When your clips are ready, chat tags
you with a link to your review sheet. Only the person who submitted the
video reviews it.

## Step 3 - Review your clips

Each clip has its own row. Open the preview and check:

1. **Decision**: approve or reject. A blank decision blocks completion.
2. **Hook truth**: is the hook claim actually stated inside the kept
   section? If the payoff line sits after the trim-out point, extend the
   trim or reject. Never post a hook the clip does not deliver.
3. **Complete thought**: the clip should start at a sentence beginning and
   end on a finished thought. Shorter is better, but never cut the payoff.
4. **Text**: fix title, hook, commentary, description and card text.
   Check names and numbers against the `key_terms` column.
5. **Trims**: enter `trim_in` / `trim_out` in seconds, or leave blank to
   keep the suggested times.
6. **Cuts**: remove a middle section with e.g. `12.5-18`, comma-separated.
   A cut must sit inside the clip.
7. **Spliced hook**: leave `use_hook` as yes to include it, clear it to
   leave it out.

## Step 4 - Choose Complete

When every clip has a decision, choose **Complete** at the top of the sheet,
once. Within about a minute you get either a green **Received** message
(queued for rendering, chat confirms) or a red **Please fix** message
listing what to change. Fix the items, then choose Complete again.

## Step 5 - Get and post your clips

Rendering starts by itself and takes about 10 minutes or more. Chat links
you to the captions sheet in the output folder. Each row is one clip with
its video link and YouTube, TikTok and Instagram captions. Download, post,
paste the caption, and tick the posted columns so nobody posts twice.

Posting rules of thumb:
- Clean hook title, no format hashtag (platforms detect vertical shorts).
- 2-3 topic hashtags in the description, only where the brief allows.
- Credit the source in the description and on screen.
- Campaign brief rules (required tags/handles, hashtag bans, length,
  commentary/music permissions) override every default.

## Common questions

**Chat has not messaged me.** Check the queue. `Processing` means it is
still working. Over an hour in Processing: tell the admin.

**I chose Complete but nothing happened.** Wait a minute, then check the
message cell next to Complete for a red Please-fix note.

**I want to change something after Complete.** Tell the admin straight
away, before rendering finishes. After `Done`, ask for a new run.

**A clip is wrong, or I rejected everything.** Approve at least one clip or
the review will not pass. If none are good, tell the admin so the video
can be run again.
