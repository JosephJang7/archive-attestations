# Archive attestation ledger

Each row fingerprints one UTC day of the archive. `root` covers every file and log line stored that day and the previous day's root, so changing any past day breaks every later row. `.ots` files anchor each day in the Bitcoin blockchain via OpenTimestamps.

| Date (UTC) | Feeds | Files | Root |
|---|---|---|---|
| 2026-12-09 | 12 | 73 | `df78d2742aa05fa8b0d3114e93268f6287c4dee44f1f6e179befac86b276058d` |
