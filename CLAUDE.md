# CLAUDE.md

Guidance for Claude Code (and other AI assistants) working in this repository.

## What this project is

A single-process HTTP middleware that bridges **Evolution API** (unofficial WhatsApp
gateway) and **Chatwoot** (customer support inbox), in both directions, without the
echo loop that a naive two-way sync produces.

Message flow:

```
WhatsApp ──> Evolution API ──POST /webhook/:instance──> bridge ──Chatwoot REST──> Chatwoot inbox
Chatwoot ──POST /chatwoot-webhook──> bridge ──Evolution /message/sendText──> WhatsApp
```

The "sem loop" (loop-free) part in the README is the core value of the project: when an
agent replies in Chatwoot, the bridge sends it to WhatsApp, and Evolution then echoes
that same message back as a `fromMe` event. Without suppression, that echo would be
re-posted into Chatwoot forever. See **Anti-loop mechanism** below.

## Repository layout

The entire application is three files. There is no `src/`, no build step, no bundler.

| File           | Role |
| -------------- | ---- |
| `index.js`     | The whole app: config, routing table, Chatwoot/Evolution clients, both webhooks, health endpoint, server bootstrap. ~180 lines. |
| `package.json` | Deps and the single `start` script. |
| `README.md`    | Two lines, Portuguese. |

There is **no lockfile**, no `.gitignore`, no CI workflow, no Dockerfile, no tests, and
no linter/formatter config. Don't assume any of those exist when writing instructions or
commands.

## Running it

```bash
npm install
npm start          # === node index.js
```

Listens on `PORT` (default `3100`). Verify with:

```bash
curl localhost:3100/health
# {"status":"running","v":9,"ffmpeg":true,"instances":["casadafe-c01", ...]}
```

Node 22 is what the environment provides; the code itself is ES5-flavoured CommonJS and
works on much older runtimes.

There is no test suite. To validate a change, exercise the endpoints directly with
`curl` using a realistic Evolution `messages.upsert` body or a Chatwoot `message_created`
body, and read the console log lines.

## Configuration

### Environment variables

| Variable                 | Purpose |
| ------------------------ | ------- |
| `CHATWOOT_URL`           | Chatwoot base URL |
| `CHATWOOT_API_TOKEN`     | Chatwoot agent/admin API access token (`api_access_token` header) |
| `CHATWOOT_ACCOUNT_ID`    | Chatwoot account id (default `1`) |
| `EVOLUTION_URL`          | Evolution API base URL |
| `EVOLUTION_APIKEY`       | Evolution API key (`apikey` header) |
| `PORT`                   | HTTP port (default `3100`) |

**Every one of these has a hardcoded production fallback in `index.js`, including a live
Chatwoot API token and Evolution API key.** This is a real problem, not a style nit:
those credentials are committed to git history. When touching this area:

- Never add new hardcoded secrets, and never copy the existing ones into other files,
  documentation, commit messages, or PR bodies.
- Prefer moving toward env-only config (`process.env.X` with no literal fallback, failing
  fast at boot when required values are missing).
- Rotating the leaked credentials is an operational task for the maintainer; scrubbing
  them from the source does not un-leak them.

### `INSTANCE_MAP` — the routing table

`INSTANCE_MAP` at the top of `index.js` maps an Evolution instance name to a Chatwoot
inbox. It is the one piece of config you actually edit for day-to-day operations:

```js
'casadafe-c01': { inbox_id: 5, inbox_identifier: '...', phone: '67991746143', label: 'C01' }
```

- The key must match the Evolution instance name, which is both the `:instance` path
  segment on the inbound webhook and the instance used for outbound `sendText`.
- `inbox_id` is the Chatwoot inbox id; the reverse lookup in `/chatwoot-webhook` scans
  this map for a matching `conversation.inbox_id`, so **`inbox_id` values must be unique**.
- `label` is a short tag used only in log lines and in the anti-loop cache key.
- `inbox_identifier` and `phone` are currently **dead fields** — declared but never read.
  Leave them alone unless you are wiring up a feature that needs them.

Adding a new WhatsApp number means adding an entry here and restarting; there is no
dynamic registration.

## Endpoints

### `POST /webhook/:instance` — Evolution → Chatwoot

1. Look up `:instance` in `INSTANCE_MAP`; unknown instance → `{s:'unknown'}`.
2. Accept only `messages.upsert` / `MESSAGES_UPSERT` events.
3. Skip group chats (`@g.us`) and `status@broadcast`.
4. `extractContent()` pulls text from the WhatsApp message envelope. A `protocolMessage`
   returns `null`, which is the sentinel for "drop this silently" (`{s:'protocol'}`) —
   do not conflate it with the empty string, which means "no caption, media only".
5. `getMediaType()` classifies audio/image/video/document/sticker; media is fetched and
   attached (see **Media handling**).
6. If `key.fromMe`, the message is an agent reply echoed back by WhatsApp: consume the
   anti-loop token if present (`{s:'anti_loop'}`), otherwise treat it as an *outgoing*
   message typed on the phone and mirror it into Chatwoot with `message_type: 'outgoing'`.
7. Otherwise post as `message_type: 'incoming'`.

### `POST /chatwoot-webhook` — Chatwoot → WhatsApp

Only handles `message_created` where the message is `outgoing`, non-private, has content,
and is not an `activity`. Resolves the destination phone number from, in order:
`conversation.meta.sender.phone_number` → `sender.identifier` (`whatsapp:` prefix
stripped) → `sender.phone_number`; all non-digits are stripped. Registers the anti-loop
token, then calls Evolution `POST /message/sendText/:instance`.

**Outbound is text-only.** Attachments sent from Chatwoot are not forwarded to WhatsApp —
`m.content` empty means the event is skipped entirely. Adding outbound media would mean
new Evolution endpoints (`/message/sendMedia/...`) and a matching anti-loop key strategy.

### `GET /health`

Returns `{status, v, ffmpeg, instances}`. The `v: 9` field and the `Bridge v9` boot log
are a hand-maintained internal revision counter, **independent of `package.json`'s
`version` (currently `2.0.0`)**. If you bump one, bump the other two deliberately; they
have drifted before.

## Anti-loop mechanism

State lives in the module-level `sentFromChatwoot` object.

- Key: `` `${label}:${digitsOnlyPhone}:${content.slice(0,50)}` ``.
- Set when `/chatwoot-webhook` dispatches a message to WhatsApp, with a 60 s
  `setTimeout` that deletes it.
- Consumed (deleted) by the first matching `fromMe` event in `/webhook/:instance`.

Consequences to keep in mind before changing anything here:

- The key is derived from content, so two identical replies within 60 s share one token —
  the second echo will be mirrored into Chatwoot as a duplicate.
- The content used for the key on the inbound side comes from `extractContent()`, so any
  change to how text is extracted, trimmed, or prefixed silently breaks suppression.
- Phone-number normalisation must match on both sides (digits only, no `+`).

## In-memory caches

`cache` maps `` `${inbox_id}:${number}` `` → `{contact_id, conv_id}`.

- `getOrCreateContact()` checks the cache, then Chatwoot `/contacts/search`, then creates.
- `getOrCreateConv()` checks the cache and re-validates that the conversation is still
  `open` or `pending`; otherwise it scans the contact's conversations for an open one in
  the right inbox, and only then creates a new one. Resolved conversations therefore
  produce a fresh conversation on the next message, which is intended.

Both caches (`cache` and `sentFromChatwoot`) are plain objects in process memory:
**they are lost on restart and are not shared across replicas.** This app is
single-instance by design. Never scale it horizontally without moving this state to a
shared store, and be aware that `cache` and `sentFromChatwoot` grow unbounded
(`sentFromChatwoot` self-expires; `cache` does not).

## Media handling

1. `downloadMediaFromEvolution()` — `POST {EVOLUTION_URL}/chat/getBase64FromMediaMessage/:instance`
   with `{message: {key, message}}`, returns a Buffer or `null`.
2. `prepareMediaBuffer()` — for audio, transcodes OGG/Opus to mono 64 kbps 22.05 kHz MP3
   via ffmpeg so Chatwoot's player can handle it; everything else passes through.
3. `sendToChatwoot()` — with an attachment, switches from JSON to `multipart/form-data`
   (`attachments[]`) posted with a raw `axios` call rather than the shared `cwApi` client,
   because the shared client pins `Content-Type: application/json`.

`fluent-ffmpeg` + `ffmpeg-static` are loaded in a `try/catch` at boot and the whole app
degrades gracefully when they are unavailable (`ffmpeg = null`, audio forwarded as-is).
**Preserve that optionality** — do not turn ffmpeg into a hard require. Same for the
transcode itself: a conversion failure falls back to the original OGG rather than
dropping the message.

Temp files go to `os.tmpdir()` via `writeTempFile()` and are always removed in a
`finally` block. Any new temp-file path must do the same.

Size ceilings: `express.json({limit: '25mb'})` inbound; 50 MB `maxContentLength`/
`maxBodyLength` on the Chatwoot upload. Timeouts: 20 s Chatwoot JSON, 60 s Chatwoot
upload, 30 s Evolution media download, 15 s Evolution sendText.

## Conventions to follow

**Always return HTTP 200 from webhook handlers.** Every path — unknown instance, skipped
event, missing phone number, downstream error — responds `200` with a short status
object: `{s: 'ok' | 'skip' | 'unknown' | 'protocol' | 'anti_loop' | 'no_map' | 'no_ph'}`.
This is deliberate: a non-2xx makes Evolution and Chatwoot retry, which multiplies
duplicates. Errors are logged, never propagated as status codes. Keep new branches
consistent with this, and keep the `s` values short.

**Match the existing code style**, even though it is dated. `index.js` uses `var`,
`function` expressions, string concatenation instead of templates, single-line function
bodies, and empty `catch (e) {}` blocks for best-effort lookups. Consistency inside this
file beats modernising one function in isolation. `async`/`await` is used for the request
flows; keep that.

**Logging format** is `[<ISO timestamp>] [<LABEL>] <message>`, with payload text truncated
(`.substring(0, 80)`) and error bodies truncated (`.substring(0, 200)`). Never log full
message bodies, attachment contents, tokens, or API keys.

**Keep everything in `index.js`** unless the change is large enough to justify a real
restructure — and say so explicitly if you propose one rather than splitting files as a
side effect of an unrelated task.

Portuguese appears in the README, the package description, and some log strings; English
dominates the code. Match whatever the surrounding text uses rather than normalising.

## Deployment

The default URLs point at Railway deployments (`*.up.railway.app`) and `npm start` is the
only entry point, so the deployment target is a plain Node process with env vars set by
the platform. There is nothing in-repo describing it — no Procfile, no Dockerfile, no
workflow — so don't invent deployment steps.

## Git workflow

- Default branch: `main`.
- Commit messages are short imperative English one-liners, e.g. `Refactor ffmpeg loading
  and media handling`, `Update package version and description`. No conventional-commit
  prefixes, no body, no issue references.
- Push feature work to a branch and open a PR; there is no PR template in this repo.
