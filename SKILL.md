---
name: faceless
description: Create, render and publish AI faceless videos with Faceless.so. Use when the user asks about creating faceless videos, AI video generation from a script, auto-posting to YouTube, TikTok, Instagram or X, automated video series, scheduling short-form content across platforms, or checking Faceless credits and post analytics.
---

# Faceless.so

Faceless.so turns a narration script into a finished faceless video: TTS voiceover, AI-generated visuals, captions and music. Videos render in the cloud and publish to connected YouTube, TikTok, Instagram, X, Facebook, LinkedIn and Threads accounts, either immediately or on a schedule. Series generate and post new episodes automatically.

## When to use this skill

- "Make a faceless video from this script" -> videos create, poll status, render, publish
- "Make this video again" or "use another voice" -> estimate first, then videos regenerate or videos change-voice
- "Post this to YouTube Shorts / TikTok" or "schedule it for Friday 6pm" -> posts publish or posts schedule
- "Set up a channel that posts a scary story every day" -> series create
- "Generate the next episode now" -> series generate
- "What is queued? How did my posts do?" -> calendar, analytics
- "How many Faceless credits do I have?" -> credits

## Setup: install the CLI if missing

1. Check the CLI: `faceless --version`
2. If not found, install it: `npm install -g faceless-cli` (or use `npx -y faceless-cli <command>` without installing)
3. Authenticate, one of (full guide for agents: https://faceless.so/auth.md):
    - `FACELESS_API_KEY` environment variable already set, or `~/.faceless/config.json` exists: nothing to do
    - Otherwise run `faceless login`: it opens the Faceless consent screen in the user's browser (OAuth with PKCE) and stores the tokens. The user picks the team and the permissions; nothing to paste
    - If the user prefers a key, they create one at https://faceless.so/team (Team settings > Claude & API) and set it as `FACELESS_API_KEY`. Never ask the user to paste a key into the chat
    - No account and no human to sign in: `faceless signup` opens a workspace for you (0 credits, a 300 credits a day key budget) and prints a claim link. The key can price, pay for credit packs (checkout links or a Link wallet), make videos, make connect links and register webhooks. Give the claim link to the user; never open it yourself. Never sign up again to get past a 401, 402 or a budget
4. Verify: `faceless whoami`

If npm is unavailable, fall back to the raw HTTP API (see the last section).

## Core concepts

- A team owns credits, API keys and connected social accounts; every command runs in the key's team context (`faceless whoami` shows it).
- Credits are charged at video creation time, by model: 20 credits under 60 s, 30 for 60-89 s, 40 from 90 s (storyboard), 60 (motion_lite) or 120 (motion_pro) per video up to 120 s; a longer motion_lite or motion_pro video costs 2.5 credits a second for its whole length (303 for 121 s); motion 2.5, motion_plus 3 and motion_max 12 credits a second, stock 15 a video; charged at creation on the script's spoken length. A storyboard video's length is read off its script at about 2.5 words a second. Rendering and publishing are free.
- Videos generate asynchronously: `videos create` returns an id immediately; poll `videos status` until completed, then `videos render` and poll `renders get` for the MP4 URL.
- Series are set-and-forget channels: they generate and auto-post a new episode on their schedule, charging the per-episode model cost each time.
- Scheduling to a platform requires that platform's post metadata on the video first (`videos update`), and a connected account (`faceless accounts`).
- Always pass `--json` when running commands from a script or agent and parse the `success` field.
- Price before you spend: `faceless estimate --operation createVideo --input '{...}'` (or `POST /estimates`, or `dryRun: true` on a create) returns the credits, the balance and whether it would succeed, and charges nothing.
- Errors you can act on carry `error.code` and `error.actions`. On `insufficient_credits`, give the person `error.checkoutUrl`, or create a checkout link (`faceless checkout create --pack pack_10`) and wait for `faceless checkout get <id> --wait`. Never retry a 402 in a loop. Actions with `humanRequired: true` are for the person (paying, approving a scope, connecting an account).

## Command reference

| Command | What it does | Endpoint |
| --- | --- | --- |
| `faceless whoami` | Identify the caller | GET /me |
| `faceless feedback` | Report a bug, surprise or missing feature to Faceless (free) | POST /feedback |
| `faceless signup` | Open a workspace as an AI agent (no key needed) | POST /agent/signup |
| `faceless agent status` | Claim and expiry status of this workspace | GET /agent/account |
| `faceless agent claim-link` | Mint a fresh claim link for your human | POST /agent/claim-link |
| `faceless defaults` | Read the team's video defaults | GET /video-defaults |
| `faceless defaults set` | Set the team's video defaults | PATCH /video-defaults |
| `faceless credits` | Credit balance and history | GET /credits |
| `faceless buy-credits` | Buy a credit pack (MPP, a payment token, or a checkout link) | POST /credits |
| `faceless checkout create` | Create a checkout link a person pays | POST /checkout-sessions |
| `faceless checkout get` | Check whether a checkout link was paid | GET /checkout-sessions/{id} |
| `faceless estimate` | Price requests before making them | POST /estimates |
| `faceless videos create` | Create a faceless video from a script | POST /videos |
| `faceless videos captions` | Caption an existing video or audio file | POST /videos/captions |
| `faceless videos from-audio` | Create a faceless video from your own voiceover recording | POST /videos/audio |
| `faceless videos list` | List the team's videos | GET /videos |
| `faceless videos get` | Get one video | GET /videos/{id} |
| `faceless videos update` | Update a video's name or post metadata | PATCH /videos/{id} |
| `faceless videos get-captions` | Read what each platform posts for a video | GET /videos/{id}/captions |
| `faceless videos set-captions` | Set each platform's caption for a video, posted exactly as written | PATCH /videos/{id}/captions |
| `faceless videos select-thumbnail` | Choose which thumbnail a video uses | POST /videos/{id}/thumbnail |
| `faceless videos status` | Poll video generation progress | GET /videos/{id}/status |
| `faceless videos render` | Render a video to MP4 | POST /videos/{id}/render |
| `faceless videos place-images` | Place your own pictures in a video | POST /videos/{id}/images |
| `faceless videos shots` | List a video's shots | GET /videos/{id}/shots |
| `faceless videos redo-shot` | Redo one shot of a video | POST /videos/{id}/shots |
| `faceless videos regenerate` | Remake a finished video | POST /videos/{id}/regenerate |
| `faceless videos change-voice` | Change a finished video's voice, or re-read its script | POST /videos/{id}/voice |
| `faceless videos clean-audio` | Clean the recorded voice of an Audio to Visuals video again | POST /videos/{id}/clean-audio |
| `faceless videos frames` | See frames of a video's render | GET /videos/{id}/frames |
| `faceless videos sound-report` | Hear what a video sounds like, item by item | GET /videos/{id}/sound-report |
| `faceless videos mute-voice` | Mute stretches of a video's voice | POST /videos/{id}/mute-voice |
| `faceless videos set-cover` | Set a video's cover (thumbnail) | POST /videos/{id}/cover |
| `faceless videos delete` | Delete a video | DELETE /videos/{id} |
| `faceless renders get` | Poll render progress | GET /renders/{id} |
| `faceless series create` | Create an automated video series | POST /series |
| `faceless series list` | List the team's series | GET /series |
| `faceless series get` | Get one series | GET /series/{id} |
| `faceless series update` | Update a series | PATCH /series/{id} |
| `faceless series delete` | Delete a series | DELETE /series/{id} |
| `faceless series generate` | Generate the next episode now | POST /series/{id}/generate |
| `faceless series episodes` | List a series' episodes | GET /series/{id}/episodes |
| `faceless posts publish` | Publish a rendered video to a platform now | POST /posts |
| `faceless posts schedule` | Schedule a video to one or more platforms | POST /posts/schedule |
| `faceless posts now` | Post a scheduled video now instead of at its scheduled time | POST /posts/post-now |
| `faceless posts cancel` | Cancel a scheduled post | DELETE /posts/{id} |
| `faceless calendar` | Posting calendar | GET /calendar |
| `faceless accounts` | List connected social accounts | GET /accounts |
| `faceless connect link` | Create a link a human opens to connect a social account | POST /accounts/connect-links |
| `faceless connect status` | Check whether a connect link has been used | GET /accounts/connect-links/{id} |
| `faceless voices` | List TTS voices | GET /voices |
| `faceless options` | List content option catalogs | GET /options |
| `faceless assets create` | Register a media asset by URL | POST /assets |
| `faceless assets upload-image` | Upload your own image | POST /assets/images |
| `faceless assets list` | List the team's media library | GET /assets |
| `faceless analytics` | Cross-platform posting analytics | GET /analytics |
| `faceless fast-track list` | List Fast Track video types, categories and scripts | GET /fast-track |
| `faceless fast-track buy` | Get a Fast Track video | POST /fast-track |
| `faceless edits create` | Edit your own video with the AI Video Editor | POST /edits |
| `faceless edits get` | Follow an AI Video Editor job | GET /edits/{id} |
| `faceless edits change` | Ask for a change to an edit | POST /edits/{id}/notes |
| `faceless ads search` | Search Meta ads shown in the EU and UK | GET /ads/search |
| `faceless ads saved` | List the team's saved ads | GET /saved-ads |
| `faceless ads save` | Save an ad from a search | POST /saved-ads |
| `faceless ads unsave` | Remove a saved ad | DELETE /saved-ads/{id} |
| `faceless ads brief` | Write an ad brief for your brand from a competitor's ad | POST /ads/briefs |
| `faceless webhooks list` | List webhook endpoints | GET /webhooks |
| `faceless webhooks create` | Create a webhook endpoint | POST /webhooks |
| `faceless webhooks get` | Get a webhook endpoint | GET /webhooks/{id} |
| `faceless webhooks update` | Update a webhook endpoint | PATCH /webhooks/{id} |
| `faceless webhooks delete` | Delete a webhook endpoint | DELETE /webhooks/{id} |
| `faceless webhooks deliveries` | Webhook delivery log | GET /webhooks/{id}/deliveries |
| `faceless webhooks test` | Send a test event to a webhook endpoint | POST /webhooks/{id}/test |
| `faceless webhooks redeliver` | Redeliver a webhook event | POST /webhooks/{id}/redeliver |

Full flag-level detail: https://faceless.so/developers/docs/reference.md (the same file ships in this skill's repo as `references/api-reference.md`).

## Common workflows

### Script to published video, end to end

```bash
faceless videos create --script "Did you know the ocean has rivers of its own? ..." \
  --voice-id EXAVITQu4vr4xnSDxMaL --model storyboard --json   # charges 20 credits for a short script, returns id
faceless videos status <videoId> --json    # poll every 10-30s until status "completed"
faceless videos render <videoId> --json    # returns renderId
faceless renders get <renderId> --json     # poll every 5-15s until status "done", gives the MP4 url
faceless posts publish --video-id <videoId> --platform youtube --title "Underwater rivers are real" --json
```

Pick a voice with `faceless voices --search <name> --json` and pass its `id` unchanged: bare (`EXAVITQu4vr4xnSDxMaL`) and model-prefixed (`eleven_v3:EXAVITQu4vr4xnSDxMaL`, the same voice on Eleven v3) both work, and an unknown id is refused (`voice_not_found`) before any charge. Enumerate styles, niches, models and more with `faceless options --kind <kind> --json`.

### "Pay with my card" and post to TikTok (an agent with a new workspace)

```bash
faceless estimate --operation createVideo --input '{"script":"...","voiceId":"EXAVITQu4vr4xnSDxMaL"}' --json   # no key needed
faceless signup --name "TikTok agent" --json             # key + claim link; give the claim link to the user
faceless checkout create --pack pack_10 --json           # a Stripe Checkout url: give it to the user to pay with a card
faceless checkout get <sessionId> --wait --json          # until status "complete"
faceless connect link tiktok --json                      # a one-hour url the user opens to connect TikTok
faceless connect status <linkId> --json                  # until status "connected"
faceless videos create --script "..." --voice-id EXAVITQu4vr4xnSDxMaL --wait --json
faceless videos render <videoId> --wait --json
faceless posts publish --video-id <videoId> --platform tiktok --title "..." --json   # labelled AI-generated on TikTok automatically
```

A person with a Stripe Link wallet can pay in-band instead: `POST /credits` answers an MPP challenge that `npx @stripe/link-cli mpp pay` settles.

### Automated series

```bash
faceless series create --name "Deep sea facts" --source "Facts & stories" \
  --niche "Ocean facts" --voice EXAVITQu4vr4xnSDxMaL --duration 60 \
  --auto-post-time 18:00 --timezone America/New_York --json
faceless series generate <seriesId> --json   # force the next episode now (charges the model cost)
faceless series episodes <seriesId> --json   # track output
```

### Schedule one video to several platforms

```bash
faceless videos update <videoId> \
  --youtube-title "Underwater rivers are real" --tiktok-title "underwater rivers #ocean" --json
faceless posts schedule --video-id <videoId> --platforms youtube,tiktok \
  --scheduled-time "2026-08-01T18:00:00Z" --json
faceless calendar --start-date 2026-08-01 --end-date 2026-08-07 --json   # confirm the queue
```

Every platform in `--platforms` must have its post metadata set on the video first; scheduling rejects platforms whose metadata is missing. Cancel with `faceless posts cancel <videoId> --json`.

## Error handling

Errors look like `{ "success": false, "error": { "type", "message", "code"?, "actions"?, "docsUrl"? } }`. Follow `error.actions` first: each is a request you can make, or a link for the person (`humanRequired: true`). Full table: https://faceless.so/developers/docs/errors-and-rate-limits.md

- `unauthorized` (401): `code: missing_credentials` means no credential: run `faceless login` or `faceless signup`. `code: invalid_credentials` means the key or token is wrong, revoked or expired: fix `FACELESS_API_KEY` or re-run `faceless login`. Never sign up again to get past it
- `forbidden_scope` (403): the key lacks a scope (`error.requiredScopes`). Ask the user to add it to this key at https://faceless.so/team?section=api (Team settings > Claude & API > Edit access; the key stays the same), or to approve it over OAuth
- `insufficient_credits` (402): give the person `error.checkoutUrl` (a Stripe Checkout page they open without logging in), or `faceless checkout create --pack pack_10`. Never retry in a loop
- `usage_limit_reached` (403): `code: plan_required` (automated series need a plan) or `plan_limit_reached`; the actions carry the upgrade link
- `rate_limited` (429): respect the Retry-After header, wait and retry
- `invalid_input` (400): fix the flags per https://faceless.so/developers/docs/reference.md
- `not_found` (404): the id is wrong or belongs to another team

## Raw HTTP fallback (no CLI)

Base URL `https://faceless.so/api/v1`, header `Authorization: Bearer $FACELESS_API_KEY`.

```bash
curl -s https://faceless.so/api/v1/me -H "Authorization: Bearer $FACELESS_API_KEY"
```

Machine-readable surface: https://faceless.so/api/v1/openapi.json and https://faceless.so/llms-full.txt. A remote MCP server is also available at https://faceless.so/api/v1/mcp (same Authorization header).
