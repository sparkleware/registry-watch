---
type: Skill
name: New Packs Digest
category: meta
description: Daily digest of new packs added to the Sparkleware registry — compares the live pack list against a local last-seen snapshot and reports the delta
var: ""
tags: [meta, sparkleware, discovery]
---

> **${var}** — Optional. This skill takes no input; it always compares the full Sparkleware registry against your last-seen snapshot. Any value passed is ignored.

# New Packs Digest ✦

Today is ${today}. Keeps you current on the Sparkleware community without manually visiting the site. Each day this skill fetches the Sparkleware registry, compares it against the snapshot from your last run, and reports any newly-added packs.

## Goal

Produce a short digest of:
1. Total pack count (verified + auto-indexed)
2. New packs added since last run (or "none yet" on first run)
3. A one-line summary per new pack

Write the digest to `output/new-packs-digest-${today}.md`, send a short `./notify` summary, and log a status block. Idempotent — running twice without changes reports "no new packs" the second time.

## Steps

### 1. Fetch the live registry

```bash
REGISTRY_URL="https://raw.githubusercontent.com/sparkleware/sparkleware/main/src/lib/packs-snapshot.json"
LIVE_JSON="$(curl -fsSL "$REGISTRY_URL" 2>/dev/null || echo '[]')"
```

If the `curl` returns empty or `[]` (offline, rate-limited, or the sandbox network gate), retry the **same** `$REGISTRY_URL` with **WebFetch** and use its JSON body as `$LIVE_JSON` (see the Sandbox note below).

If it is still unreachable after the WebFetch retry, degrade gracefully — write a degraded digest, log `STATUS_DEGRADED`, and exit 0 instead of erroring:

```bash
if [ "$LIVE_JSON" = "[]" ] || [ -z "$LIVE_JSON" ]; then
  mkdir -p output "memory/logs"
  echo "# Sparkleware registry digest — ${today}" > "output/new-packs-digest-${today}.md"
  echo "" >> "output/new-packs-digest-${today}.md"
  echo "(Couldn't reach the Sparkleware registry today — no delta computed.)" >> "output/new-packs-digest-${today}.md"
  {
    echo "## New Packs Digest"
    echo "- **Registry packs**: (unreachable)"
    echo "- **New since last run**: 0"
    echo "- **Newest**: —"
    echo "- **Status**: STATUS_DEGRADED (registry unreachable)"
  } >> "memory/logs/${today}.md"
  ./notify <<'EOF'
*Sparkleware registry — ${today}*

Registry unreachable today — no digest. Will retry next run.
EOF
  exit 0
fi
```

### 2. Load the last-seen snapshot

```bash
SEEN_FILE="${AEON_ROOT:-.}/memory/sparkleware-seen.json"
SEEN_JSON="$(cat "$SEEN_FILE" 2>/dev/null || echo '[]')"
```

### 3. Compute the delta

Use `jq` to find packs in `$LIVE_JSON` whose `<author>/<name>` slug isn't in `$SEEN_JSON`:

```bash
NEW_PACKS="$(jq -nr \
  --argjson live "$LIVE_JSON" \
  --argjson seen "$SEEN_JSON" \
  '
  ($seen | map(.author + "/" + .name)) as $seen_slugs
  | $live
  | map(select((.author + "/" + .name) as $s | ($seen_slugs | index($s)) | not))
  | .[]
  | "  ✦ \(.author)/\(.name) — \(.description // "(no description)")"
  ')"

NEW_COUNT="$(jq -nr \
  --argjson live "$LIVE_JSON" \
  --argjson seen "$SEEN_JSON" \
  '
  ($seen | map(.author + "/" + .name)) as $seen_slugs
  | $live
  | map(select((.author + "/" + .name) as $s | ($seen_slugs | index($s)) | not))
  | length')"

NEWEST_SLUG="$(jq -nr \
  --argjson live "$LIVE_JSON" \
  --argjson seen "$SEEN_JSON" \
  '
  ($seen | map(.author + "/" + .name)) as $seen_slugs
  | $live
  | map(select((.author + "/" + .name) as $s | ($seen_slugs | index($s)) | not))
  | if length == 0 then "—" else (.[0].author + "/" + .[0].name) end')"

LIVE_COUNT="$(echo "$LIVE_JSON" | jq 'length')"
```

### 4. Write the digest to `output/`

Build the digest and write it to `output/new-packs-digest-${today}.md` — this file is the full record. Also echo it so a manual run shows the result:

```bash
mkdir -p output
OUT_FILE="output/new-packs-digest-${today}.md"

{
  echo "       ✦"
  echo "     ✧   ✧"
  echo "   ✦  ●  ✦       Sparkleware digest — ${today}"
  echo "     ✧   ✧"
  echo "       ✦"
  echo ""
  echo "Registry has ${LIVE_COUNT} pack(s) listed."
  echo ""
  if [ -z "$NEW_PACKS" ]; then
    echo "No new packs since last run ✦"
  else
    echo "## New since last run"
    echo ""
    echo "$NEW_PACKS"
  fi
  echo ""
  echo "Browse all: https://sparkleware.fun"
} > "$OUT_FILE"

cat "$OUT_FILE"
```

### 5. Persist the new snapshot

```bash
mkdir -p "$(dirname "$SEEN_FILE")"
echo "$LIVE_JSON" > "$SEEN_FILE"
```

Next run compares against this updated snapshot, so only NEWER additions get reported.

### 6. Notify

Send a SHORT summary via `./notify` — the file above is the full record; this line is what reaches the operator:

```
*Sparkleware registry — ${today}*

${NEW_COUNT} new pack(s). Newest: ${NEWEST_SLUG}.

Full digest: https://github.com/${GITHUB_REPOSITORY}/blob/main/output/new-packs-digest-${today}.md
```

When `NEW_COUNT` is 0, send a one-line quiet notice instead (`No new Sparkleware packs today ✦`) rather than padding the message.

### 7. Log

Append one status block to `memory/logs/${today}.md`:

```
## New Packs Digest
- **Registry packs**: ${LIVE_COUNT} listed
- **New since last run**: ${NEW_COUNT}
- **Newest**: ${NEWEST_SLUG}
- **Status**: STATUS_OK | STATUS_QUIET (no new packs) | STATUS_DEGRADED (registry unreachable)
```

Use `STATUS_OK` when at least one new pack was found, `STATUS_QUIET` when the registry was reachable but nothing changed, and `STATUS_DEGRADED` when the registry couldn't be reached (see Step 1).

## Sandbox note

WebFetch and WebSearch are built-in Claude tools that bypass the GitHub Actions sandbox network gate. Use those for external reads; if a curl call returns empty in the sandbox, retry the same URL with WebFetch. This skill reads a JSON feed, so `curl` stays the primary read for `packs-snapshot.json` — but if it comes back empty, re-fetch the same `$REGISTRY_URL` with WebFetch and parse its JSON body before computing the delta.

## Notes

- Requires `curl` and `jq` (both are standard on Aeon installs).
- Reads from `packs-snapshot.json` which is generated by the Sparkleware build's `pnpm enrich` step. The snapshot lags real registry changes by up to 24h (next daily-refresh cron run).
- Stores no PII; only `memory/sparkleware-seen.json` (snapshot) and the `output/` + `memory/logs/` files are written.
- Safe to run on any schedule — pure read + diff, no destructive ops.
