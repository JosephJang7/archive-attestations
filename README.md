# Archive attestations

This repository publishes daily **fingerprints** (SHA-256 hashes) of a private data archive.
It contains no data and no source names, only proof that specific files existed by the time each
day's entry was committed, and that they haven't been changed since.

- `days/YYYY-MM-DD.json`: one `root` hash per UTC day, plus `prev_root`, which links each day to
  the one before (a hash chain).
- `days/*.ots`: OpenTimestamps proofs anchoring each day file in the Bitcoin blockchain.
  Check one with `ots verify days/2026-12-10.json.ots`.
- `LEDGER.md`: a summary table.

To audit a day, the archive owner gives you that day's private summary and snapshot files.
The SHA-256 of the summary (canonical JSON, without its `root` field) must equal the published
root, and the summary's per-feed hashes must match the files.
