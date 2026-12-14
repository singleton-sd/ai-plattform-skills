---
name: Using Singleton SD Postiz for social posting
description: >-
  Draft, schedule and check social posts through Singleton SD's self-hosted
  Postiz (content.singletonsd.com) with the public API or MCP. Use whenever an
  agent drafts, schedules, lists or uploads media for a social post in Postiz,
  or hits the MCP media error "URL must contain the domain: uploads.postiz.com".
  Covers the known Postiz Cloud MCP relay bug and the direct-to-server workaround.
tags: [marketing, social-media, postiz, mcp, api, known-issue]
audience: [marketers, engineers, agents]
status: draft
---

# Using Singleton SD Postiz for social posting

How agents schedule and draft social posts through Singleton SD's self-hosted Postiz instance. This is the agent path. It applies to every product. It is not a guide for using the admin UI.

## Where it lives

- Public API base: `https://content.singletonsd.com/api/public/v1/`
- Docs: [docs.postiz.com/public-api](https://docs.postiz.com/public-api/introduction) (self-hosted paths are the same, under this base)
- Admin UI: `https://admin.content.singletonsd.com`. Agents never open it and never use the owner's login.
- Decision record: ADR-023 in `singleton-sd/engineering` (private). Install ticket: SSD-1588.

## Authentication

All requests use the header:

```http
Authorization: <key>
```

Do **not** add a `Bearer` prefix.

- Key Vault: `ssd-global-kv-prod-ae`, secret name `postiz-social-media-api-token`. The key covers the whole Postiz organisation, not one product.
- The value may already be in the process environment as `POSTIZ_SOCIAL_MEDIA_API_TOKEN`. Check with `[ -n "$POSTIZ_SOCIAL_MEDIA_API_TOKEN" ] && echo set` (never echo the value). If it is unset, read it from Key Vault through your platform's sanctioned secret path, then load it into the process.
- Never print, log, or write the key to a file, ticket, chat, repo, or screenshot. Pipe it straight into the HTTP client, or read it in-process from the environment.
- `GET /me` returns the workspace in `organization` and `user: null` for this API key (keys belong to the organisation, not a person).

Example (the key never appears in the script's output):

```bash
python3 - <<'ENDREQUEST'
import os, urllib.request
token = os.environ["POSTIZ_SOCIAL_MEDIA_API_TOKEN"]
req = urllib.request.Request(
    "https://content.singletonsd.com/api/public/v1/is-connected",
    headers={"Authorization": token, "Accept": "application/json"},
)
with urllib.request.urlopen(req, timeout=30) as resp:
    print(resp.status, resp.read().decode())
ENDREQUEST
```

## MCP: two routes, and a known media bug

There are two ways to reach Postiz over MCP. They behave differently for posts with media.

1. **Postiz MCP connector through Postiz Cloud's relay** (for example the in-app Postiz connector in some agent platforms). It goes through Postiz Cloud's MCP relay, not straight to our server. That relay checks attachment URLs against Postiz Cloud's own allowed domains, so any post with an image or video fails with `URL must contain the domain: uploads.postiz.com`, even though the instance is self-hosted. Our server's `RESTRICT_UPLOAD_DOMAINS` setting can't change this, and restarting the connector doesn't help. Text-only posts and read tools (list, schema, posts) work through it.
   - Upstream bug reports (open as of 14 Dec 2026): [gitroomhq/postiz-app#2278](https://github.com/gitroomhq/postiz-app/issues/2278) and [#2377](https://github.com/gitroomhq/postiz-app/issues/2377). Check them before assuming the bug is still there.
2. **Direct MCP to our server (use this for anything with media).** `POST https://content.singletonsd.com/api/mcp` with header `Authorization: <key>` (no `Bearer`) and `Accept: application/json, text/event-stream`. Do the JSON-RPC calls in-process (Python): `initialize`, then `notifications/initialized`, then `tools/call`, sending back the `mcp-session-id` response header on every call after `initialize`. Confirmed working on 14 Dec 2026 for Facebook and Instagram drafts with an image. `admin.content.singletonsd.com/api/mcp` is blocked; use the `content.` host.
   - Tools: `integrationList`, `integrationSchema`, `integrationSchedulePostTool` (`type` = `draft`, `schedule` or `now`), `mediaListTool`, `postsListTool`, `deletePostTool`, `integrationConnectTool`.
   - Attachments must be files already in the Postiz media library (their URL on our upload domain, from `mediaListTool` or an upload).
   - Instagram posts need at least one attachment. Ask the owner before setting `made_with_ai`.

The public HTTP API below also works and doesn't depend on either MCP route.

Minimal direct-MCP sketch (the key never appears in output):

```python
import os, json, urllib.request
URL = "https://content.singletonsd.com/api/mcp"
TOKEN = os.environ["POSTIZ_SOCIAL_MEDIA_API_TOKEN"]
sid = None
def rpc(method, params=None, id_=None):
    global sid
    msg = {"jsonrpc": "2.0", "method": method}
    if params is not None: msg["params"] = params
    if id_ is not None: msg["id"] = id_
    h = {"Authorization": TOKEN, "Content-Type": "application/json",
         "Accept": "application/json, text/event-stream"}
    if sid: h["mcp-session-id"] = sid
    r = urllib.request.urlopen(urllib.request.Request(URL, json.dumps(msg).encode(), h), timeout=60)
    sid = r.headers.get("mcp-session-id") or sid
    body = r.read().decode()
    # responses may be SSE: take the last "data:" line
    lines = [l[5:].strip() for l in body.splitlines() if l.startswith("data:")]
    return json.loads(lines[-1]) if lines else (json.loads(body) if body.strip() else None)
rpc("initialize", {"protocolVersion": "2025-03-26", "capabilities": {},
                   "clientInfo": {"name": "agent", "version": "1"}}, 1)
rpc("notifications/initialized")
print(rpc("tools/call", {"name": "integrationList", "arguments": {}}, 2))
```

## Rate limit

The Singleton SD public API is limited to **10 requests per minute, burst 5**. Stay well under that (pause several seconds between calls; no polling loops). Official Postiz Cloud docs mention 30 requests/hour; ignore that figure for this instance.

## Read-only checks (do these first)

| Action | Method | Path |
| --- | --- | --- |
| Verify the key | `GET` | `/is-connected`: expect `{"connected": true}` |
| Workspace | `GET` | `/me`: expect organisation name `Singleton SD` |
| Connected channels | `GET` | `/integrations` (optional `?group=`). Each item has `id`, `name`, `identifier` (e.g. `instagram`, `facebook`, `youtube`) |
| List posts | `GET` | `/posts?startDate=<UTC ISO>&endDate=<UTC ISO>` (both required). States include `DRAFT`, `QUEUE`, `PUBLISHED`, `ERROR` |

Before scheduling to a new channel, fetch that integration's settings schema and honour the returned `rules` and per-field descriptions.

## Create a draft (do not schedule first)

`POST /posts` with JSON. Top-level `type` is `draft`, `schedule`, or `now`. Always start with `draft`. Required top-level fields: `type`, `date` (UTC ISO-8601; still required for drafts), `shortLink`, `tags`.

Promote a reviewed draft later with `PUT /posts/{id}/status` and body `{"status":"schedule"}` (uses the stored date). Move it back with `{"status":"draft"}`.

Delete with `DELETE /posts/{id}`. This deletes **every post in the same group**, not only one platform.

Do not create a post, draft, or upload until the target channel exists in `/integrations` and the rules in "When you may publish" are met.

### Instagram draft (Facebook Business-linked)

`POST https://content.singletonsd.com/api/public/v1/posts`

```json
{
  "type": "draft",
  "date": "2026-12-14T08:00:00.000Z",
  "shortLink": false,
  "tags": [],
  "posts": [
    {
      "integration": { "id": "YOUR_INSTAGRAM_INTEGRATION_ID" },
      "value": [
        {
          "content": "CAPTION",
          "image": [
            { "id": "UPLOADED_MEDIA_ID", "path": "UPLOADED_MEDIA_PATH" }
          ]
        }
      ],
      "settings": {
        "__type": "instagram",
        "post_type": "post",
        "is_trial_reel": false,
        "collaborators": []
      }
    }
  ]
}
```

- Replace `YOUR_INSTAGRAM_INTEGRATION_ID` with the `id` from `GET /integrations` (`identifier` should be `instagram`, not `instagram-standalone`).
- For a Story, set `post_type` to `story`. For a Reel or feed video, keep `post_type` as `post` and use the uploaded video's `id` and `path`. Add `"made_with_ai": true` when the content must carry Instagram's AI label.
- `image[].id` and `image[].path` must come from a Postiz upload (see Media). Optional `alt` (images only, Instagram, up to 1000 characters) and `thumbnailTimestamp` (milliseconds into a video) are supported on Instagram.
- A standalone Instagram channel would use `"__type": "instagram-standalone"`. Prefer the Facebook Business-linked `instagram` integration (Reels music/audio only works on that path).

## Media

- Upload: `POST /upload` as multipart form field `file`. Response includes `id` and `path` to put in the post's `image` array. Optional `adjust=true` resizes/re-encodes in the background; wait until status is `ready` before publishing.
- Every attachment in a post **must** be a Postiz-uploaded `id`/`path`. Raw local paths and external URLs are rejected by most providers.
- **Do not upload real campaign or product media until Cloudflare R2 (`postiz-media`) is live** and a public upload has been proven. Until then, server-side uploads are not backed up. Source files stay in Google Drive; copy into Postiz only when storage is ready.
- Remote-URL upload tools only accept a public http(s) URL, not a local or private file.

## Channels (owner only)

Only the owner connects channels, with an OAuth click in the admin UI. Agents do not drive the admin UI with the owner's login, and they do not start an OAuth connect flow unless the owner is explicitly doing that step.

Typical order for a product: Instagram (Facebook Business-linked, not Standalone) first, then that product's Facebook Page, then YouTube, LinkedIn, and TikTok as each provider app is ready. Pick only that product's own Page/account, never an unrelated Page.

Redirect URIs are `{FRONTEND_URL}/integrations/social/{provider}` (for this instance, `FRONTEND_URL` is expected to be `https://admin.content.singletonsd.com`). Confirm with Singleton Deploy before asking anyone to change a provider console.

## When you may publish

1. **Owner approval first.** Nothing is scheduled or published without the owner's approval of that exact post in the tracking task (or an explicit chat approval). A draft may be created only as staging for a post that is already approved, or as a clearly labelled non-public test that will not be scheduled until approved.
2. **Draft-first test.** Before the first real schedule on a new channel, create a draft on that channel, confirm it appears in `GET /posts`, and only then schedule (still after approval).
3. **No double-posting.** If the same item is already scheduled or posted in Meta Business Suite Planner (or another scheduler), leave it there. Do not also create it in Postiz. Keep using the existing scheduler until that item has gone out.
4. **No immediate publish** (`type` of `now`) unless the owner asked for an immediate publish of that exact post.
5. Stay on the product's own channels.

## TikTok note

If TikTok is connected later, `content_posting_method` must be `"DIRECT_POST"` unless the owner asked to finish the post inside the TikTok app. `"UPLOAD"` only drops the file into the TikTok inbox.

## Don'ts

- Never use the Postiz web UI with the owner's login.
- Never put the API key in chat, tickets, git, logs, or files.
- Never upload real media until R2 is live.
- Never schedule or publish without owner approval.
- Never double-book a post that already lives in Meta Business Suite (or another scheduler).
