# Archive attestation ledger

Each row fingerprints one UTC day of the archive. `root` covers every file and log line stored that day and the previous day's root, so changing any past day breaks every later row. `.ots` files anchor each day in the Bitcoin blockchain via OpenTimestamps.

| Date (UTC) | Feeds | Files | Root |
|---|---|---|---|
