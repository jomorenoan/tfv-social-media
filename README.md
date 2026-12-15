# tfv-social-media

Publishing queue for **The Filing Vault** short-form content (YouTube Shorts, TikTok, Instagram Reels) and community posts, scheduled through Buffer.

> **Public repository: only upload content that is already approved for publishing.** Everything here is world-readable, including media that has not gone live yet. No drafts, no private notes, no keys or tokens, no unverified claims.

Educational content only. Not financial or investment advice.

## Structure

```
posts/
  _plantilla/                 copy this folder to start a post
  YYYY/MM/
    YYYY-MM-DD_<platform>_<slug>/
      copy-<platform>.md      caption, ready to paste into Buffer
      meta.json               channel, date, status, Buffer ids, content ids
      tfv_<platform>_<type>_<YYYYMMDD>_<slug>_<nn>.mp4|png|jpg
```

- `<platform>`: `youtube`, `tiktok`, `instagram`, `facebook`, `linkedin`, `x`.
- `<slug>`: lowercase, hyphens, no accents or spaces.
- One folder per post per platform. A clip variant is a separate folder (max 2 variants per clip, 3+ days apart).
- Media is committed in the post folder and referenced by its raw URL: `https://raw.githubusercontent.com/jomorenoan/tfv-social-media/main/<path>`.

## Status flow (`estado` in `meta.json`)

`borrador-local` (never pushed) → `listo` (approved, pushed) → `programado` (scheduled in Buffer) → `publicado`.

Only `listo` or later is pushed to this repository.

## Rules

1. Nothing is pushed without the channel owner's approval.
2. Captions in English. Every post that discusses a company cites a primary document in the caption or the video.
3. No investment advice, no income promises, no accusations without a court ruling or document.
4. Third-party logos and people's faces are not used.
5. Do not commit secrets. Buffer channel and post IDs go in `meta.json`; API keys never do.
