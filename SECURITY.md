# Security

## Secrets handling in the reference build

- Each team member uses their own Gemini API key, registered through an
  invite link and stored **encrypted** in AWS Parameter Store. Keys are
  never held in n8n workflow definitions or in any sheet.
- n8n is reached through a secure tunnel and is not open to the internet.
- Preview and clip files in Drive are created by a dedicated service
  account, not by a person.
- The Google Chat webhook URL is a secret: anyone holding it can post to
  the team space. If it is ever shared by mistake, create a new one and
  replace it in both workflows.

## Never commit

- API keys, tokens, passwords, webhook URLs
- `cookies.txt` or any browser cookie export (a login key)
- Service-account JSON, `.env` files, credential exports
- Exported n8n workflow JSON before scrubbing node parameters
  (folder IDs, sheet IDs, webhook URLs hide in them)
- Client briefs, campaign documents, review sheets with real data
- Source videos, previews, rendered clips, music files
- Screenshots of dashboards, sheets or forms (they leak names, links, IDs)

## Before making any fork public

1. Search the full history, not just the working tree, for secrets.
2. Rotate anything that was ever committed, even briefly.
3. Replace real examples with synthetic ones, as done in `examples/`.
4. Confirm you have the rights to publish the code, prompts and docs,
   and a licence decision recorded in the repository.
