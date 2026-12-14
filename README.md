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
  UT1 category lists. Plain domain-per-line format; `#` comments allowed.
  Blocking a domain also blocks its subdomains.
- `blocklists/edu-allowed.txt` — custom DNS allowlist for the same policy.
  Same format. An allow entry rescues an EDU-policy client from every
  block source, including the consumer's global baseline (allow checks
  are a union across the server's blocking engines). Clients outside the
  EDU policy are unaffected. Allowing a domain also allows its subdomains.

Refresh cadence is set by the consumer (Technitium re-downloads on its
configured interval), so edits here take effect within that window, not
instantly.