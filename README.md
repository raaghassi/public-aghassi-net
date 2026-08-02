# public-aghassi-net

Public by-reference artifacts consumed by aghassi-net infrastructure over
anonymous HTTPS. Files here are fetched directly by running systems via their
raw URLs.

## URL contract

**Raw URLs are load-bearing.** Consumers reference files at:

```
https://raw.githubusercontent.com/raaghassi/public-aghassi-net/main/<path>
```

Renaming, moving, or deleting a file breaks every consumer of its URL —
update the consumers in the same change, never rename casually. All editing
happens on `main` (no dev branch): a merged change is live for all consumers
at their next refresh.

## Contents

- `blocklists/edu-blocked.txt` — custom DNS blocklist for the EDU device
  policy, consumed by Technitium's Advanced Blocking app alongside its
  category lists (StevenBlack, UT1). Plain domain-per-line format;
  `#` comments allowed. Blocking a domain also blocks its subdomains.
- `blocklists/edu-allowed.txt` — custom DNS allowlist for the same policy.
  Same format. Allow entries win over every block source, so this is the
  place to rescue a domain that a category list catches.

Refresh cadence is set by the consumer (Technitium re-downloads on its
configured interval), so edits here take effect within that window, not
instantly.