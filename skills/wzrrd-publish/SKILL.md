---
name: wzrrd-publish
description: Publish static files or directories to wzrrd.sh. Use for sharing agent-built pages, demos, receipts, docs, diagrams, or static artifacts at https://<slug>.wzrrd.sh/.
---

# wzrrd publish

Use `wzrrd` to publish static files and directories to `https://<slug>.wzrrd.sh/`.

Public CLI and skill distribution repo: `wzrrd-sh/wzrrd-cli`.

## Install

If `wzrrd` is missing:

```bash
curl -fsSL https://wzrrd.sh/install.sh | bash
```

If `~/.local/bin` is not on PATH, add it or call `~/.local/bin/wzrrd` directly.

## Publish immediately

```bash
wzrrd publish --file ./site --slug demo
```

- `--file` can be a single HTML file or a directory with `index.html` at the root.
- Anonymous publishes work without login.
- Anonymous publishes are ephemeral and expire after 24 hours.
- Anonymous responses include `claimUrl`; share/open it if the user wants the URL to become permanent.

## Permanent publishing

```bash
wzrrd login
wzrrd publish --file ./site --slug demo
```

`wzrrd login` runs a device approval flow and stores a scoped agent token at `~/.config/wzrrd/auth.json`.

## Safety defaults

- Published sites are `noindex` by default.
- Only add `--index` when the user explicitly wants search indexing.
- Prefer small static artifacts. Current anonymous limits are aggressive: 5 MB total, 1 MB per file, 50 files, 10 anonymous publishes per IP/hour.

## Diagnostics

Before debugging, run:

```bash
wzrrd doctor && wzrrd auth-status
```

## Return format

Always give the user the live URL. If the publish was anonymous, also include the `claimUrl` and remind them it expires in 24 hours unless claimed.

## Video (Pro feature)

Signed-in Pros can publish videos to `https://wzrrd.sh/v/<slug>` watch pages. Publishing runs
entirely on Cloudflare: your file lands in R2, Stream encodes it, and a durable Workflow
transcribes it and generates subtitles in six languages (en/es/pt/fr/de/ja) automatically.

```bash
wzrrd video upload ./demo.mp4 --title "My demo"
```

- Prints live progress to stderr and finishes with a JSON receipt containing `watchUrl`.
- `--no-wait` returns right after the upload completes; the Workflow continues in the cloud.
- Files over the single-PUT ceiling (5 GiB) are rejected with a pointer to `sourceUrl` mode.
- Videos are unlisted by default: the unguessable URL is the share link.

Follow-ups:

```bash
wzrrd video status <slug>       # durable Workflow phase history (encode → transcribe → translate)
wzrrd video trace <slug>        # high-cardinality event timeline (Analytics Engine)
wzrrd video transcribe <slug>   # (re)request transcription; --force redoes it
wzrrd video revoke <slug>       # watch page 404s; provider copy and original are deleted
```

If `video upload` returns 403 "Video publishing is a wzrrd Pro feature", ask Joel for a Pro
entitlement.
