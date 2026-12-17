# mc-signature-feed

Public signature feed for the anti-cheat mod scanner in
**mc-server-manager** (private app repo).

The app bundles a curated cheat-client signature database. This repo is the
optional update channel: set `settings.anticheatFeedUrl` in the app to

```
https://raw.githubusercontent.com/Dullerev4/mc-signature-feed/main/signatures.json
```

and the scanner merges this file into its catalogue on top of the bundled DB
(6 h client-side cache, retry-on-failure). **Blank URL = feed off, zero
network** — the app works fully offline on the bundled data.

## How updates work

1. Edit `signatures.json`: add build hashes to an existing entry's `sha256`
   array, add a new entry to `entries`, or add a row to `unverified`.
2. Push to `main`. Clients pick it up within ~6 hours — no app release needed.

## File shape (exactly what the app accepts)

Top level: an object. `entries` (array) is required; everything else optional.

```jsonc
{
  "version": 1,                 // informational; the app keeps its own bundled version
  "generatedAt": "...",         // informational
  "notes": "...",               // informational
  "entries": [
    {
      "id": "some-client",      // REQUIRED, stable kebab-case id
      "name": "Some Client",    // display name (ignored for ids the app already knows)
      "category": "client",     // client|automation|render|world|proxy|building|utility|map|brand (new keys allowed; 'brand' = spoofable client-fingerprint hint, report-only)
      "severity": "high",       // low|medium|high — anything else falls back to the category default
      "sha256": ["<64-hex>"],   // known build hashes; lowercase hex only, invalid ones dropped
      "modIds": ["some-client"],// in-game mod ids the scanner matches
      "brands": [],             // server brand strings (optional)
      "resourceIds": [],        // internal resource ids (optional)
      "packages": []            // maven/package coords (optional)
    }
  ],
  "unverified": [
    { "id": "...", "name": "...", "category": "...", "severity": "...", "modIds": [] }
  ]
}
```

## Trust model (enforced in code, not just policy)

- The app's bundled/curated data **wins every conflict**. The feed can never
  rename, re-categorize, re-verify, or remove a curated entry.
- On an id the app already knows, the feed contributes **only new `sha256`
  hashes** — appended, never replacing.
- A brand-new id needs at least one signal (hash / modIds / brands /
  resourceIds / packages) and is added **forced `verified:false`,
  `source:'feed'`** — low confidence, report-only, never auto-actioned.
- `unverified` rows dedupe by id; feed additions are marked `source:'feed'`.
- Any failure (no URL, network, HTTP error, bad shape) falls back to the
  bundled catalogue and surfaces a `feed.error` marker — the scanner never
  breaks because of this feed.

## Safety rule for contributors

Names and hashes come from **written threat reports or isolated static
analysis only**. Never download or execute a flagged jar on a dev machine to
"check" it.