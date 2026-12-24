# LinkedIn auto-poster — how it works

Direct LinkedIn posting via the DVS-owned OAuth app (no Zapier, no terminal, no
"remember to post"). Spec: `Documents/DVS_Publishing_Architecture_Reconciliation_S156.md` (DVS-LPS-2026-001 v2.0 §5).

**Authorship stays human — approval lives on the source post (amended S193, Rick's ruling).**
These tools only ship text whose *argument, voice and claims* were written and approved
by Rick. For a **cut**, that approval attaches to the **published blog post it is cut
from**: the post is the gate, and a cut inherits its approval. Cuts may therefore be
**generated from an approved, published post** — and may **never** exist ahead of the post
they derive from.

**AMENDED later the same session (S193):** a generated cut must be **sighted by a named
human before it ships**. Sighting takes seconds and is not an editorial pass — it is the
requirement that a human has seen what goes out in their name. **An unsighted cut is set
`held`, never left `ready`**, because `ready` publishes by default if nobody acts, and that
default is the failure mode. Record `sightedBy` and `sightedAt` on the entry. Governing rule:
`Documents/DVS_Writing_Rules.md` v1.7, the third gate (provenance).

*Superseded wording (pre-S193): "Nothing is generated."* That line predated the
post-is-the-gate rule and, read literally, forbade the cut pipeline it was meant to
protect. What it was actually guarding against — machine-authored claims going out in
Rick's name with no human behind them — still holds, and is now guarded at the source
post instead of at the cut.

**Still required for every cut:** derived from a **published** post (verify on the
destination, not the repo — the publish workflow can run late); run against
`Documents/DVS_Writing_Rules.md` (v1.6+) before queueing; no new claims, sources or
numbers that are not in the source post.

---

## Weekly content cadence (Rick, S339, 22 Dec 2026)

This queue holds the **Thursday LinkedIn feed post** only.

| Day | Post | Mechanism |
|-----|------|-----------|
| **Mon** | DVS blog post | `publish-scheduled` workflow |
| **Tue** | LinkedIn Article of Monday's post | manual |
| **Thu** | LinkedIn feed post, with a picture where one helps | **this queue** |
| **Fri** | DVS blog post | `publish-scheduled` workflow |
| **Sat** | LinkedIn Article of Friday's post | manual |

---

## Two ways to post

### 1. Scheduled (the "I never have to remember" path)
Add a pre-approved post to `linkedin-queue.json` with a `date` and `status: "ready"`.
The **`Post to LinkedIn (scheduled queue)`** workflow runs **hourly from 18:15 to 23:15 UTC**
(05:15–10:15 AEDT, 04:15–09:15 AEST; S341). It posts nothing before 07:30 Sydney time.
GitHub often starts runs late, so the first run after 07:30 does the work. It publishes any `ready` entry whose `date` is on/before today, then
commits the updated queue. Most days nothing is due → no-op.

Entry shape:
```json
{
  "id": "go-looking-for-the-no",   // unique, human-readable
  "date": "2026-06-21",            // UTC date on/after which it may post
  "visibility": "PUBLIC",          // PUBLIC | CONNECTIONS
  "status": "ready",               // ready → will post; held → never; posted/failed set by the run
  "text": "Full pre-approved post body. Use real line breaks for paragraphs.",
  "image": "scheduled/images/my-graphic.png",  // OPTIONAL: PNG or JPG, up to 8 MB
  "imageAlt": "What the picture shows."         // required when image is set
}
```
After a run, a posted entry becomes `{"status":"posted","urn":"...","postedAt":"..."}`.
A failure becomes `{"status":"failed","lastError":"..."}` and is **never auto-retried**
(no double-post risk) — fix it, then set `status` back to `"ready"` to re-arm.

**Pictures (S341).** Rick approves the picture and the text together before the entry
becomes `ready`. LinkedIn does not let you add a picture to a live post, so a post with a
picture problem does not go out as text only:
- Upload failed at LinkedIn: nothing was posted, the entry stays `ready`, and the next run retries.
- Wrong file, wrong format or no `imageAlt`: the entry becomes `failed`. Fix it, then set `ready`.

`imageAlt` is sent in LinkedIn's image `description` field. Not yet seen: whether LinkedIn
shows it to screen readers. Check on the first live picture post.

### 2. Ad-hoc (post something right now)
Run `scripts/post-adhoc.sh "your post text"` (or point it at a text file). It
base64-encodes the text and dispatches the **`Post to LinkedIn (ad-hoc)`**
workflow, which posts immediately and prints the run URL. Or use the GitHub UI:
Actions → "Post to LinkedIn (ad-hoc)" → Run workflow.

---

## It can't fail silently
Every post must return **HTTP 201 + a share URN**. If it doesn't, the workflow
**fails** and GitHub emails you — that's the whole point of this build (the old
Zapier auto-posters failed silently for weeks).

**Empty/low-queue alarm (added S178):** the runway guard in `post-linkedin-queue.mjs`
now also **fails loudly** when the queue is **empty** or **running low (≤3 `ready`
cuts left)** — so you're emailed to top up *before* a silent gap ever happens. Tune
the threshold with the `LINKEDIN_LOW_RUNWAY` env var (default 3).

Only the last run of the day (23:15 UTC) raises this alarm, so an empty queue sends one
email a day and a successful post is not reported as a failure (S341).

The daily `linkedin-post-analytics-daily` task is the independent +24h on-destination
check (P-066).

## One-time setup (Rick — credentials)
Repo secrets, set under Settings → Secrets and variables → Actions:
- `LINKEDIN_TOKEN` — member access token, scope `w_member_social` (DVS app `86rizvwac5rqb8`). ~60-day life; re-mint when it expires (a 401 in the run = expired).
- `LINKEDIN_AUTHOR_URN` — `urn:li:person:<your-id>`.

See the setup steps the agent provided alongside this build.
