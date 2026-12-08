# equity-research-commitments

Public, append-only record of SHA-256 commitments for my private research project on Indian equities.

## What this record shows

Each line of `commitments.tsv` is the SHA-256 of a private file. Together with an independent timestamp (an Internet Archive copy of this file and, for the frozen files, OpenTimestamps proofs kept privately), it lets a reviewer check later that the exact file existed by the recorded time.

It does not show what the file contains: verifying contents needs the file itself and the files it lists, which are private. It also does not show, on its own, that later paper trades followed the frozen rules; that needs the trade records, checked separately.

## What is committed

- **freeze-v1**: the manifest of strategy version 1, listing the SHA-256 of every frozen file (scoring and portfolio rules, parameter settings, universe and rebalancing rules, the cost and tax model, and the runner), as committed at the tag `freeze-v1` in the private repository.
- **The evaluation protocol**, hashed at the same tag: the paper-trading protocol, the quarterly routine and the ledger format.
- **The state at the freeze** (added after the first lines): the Git commit id of the private repository at the tag `freeze-v1`, which fixes every tracked file and the full history (a commit id is SHA-1, weaker than SHA-256, so it supplements the lines above and does not replace them); the research database and the fundamentals store used by version 1; and the index of version 1's 48 backtest runs, which lists the SHA-256 of each run's result file.
- **Later lines, one per paper-trading ledger entry**: the SHA-256 of that entry's file, published on the entry's day. Each entry file contains a fresh 32-byte private random value, so a short entry cannot be guessed from its hash, and the SHA-256 of the previous entry, so no entry can be dropped or reordered unnoticed.

## Outside the strategy freeze

- The quarterly data snapshots (prices, filings, index membership) are updated each quarter by the committed routine; each ledger entry records the SHA-256 of the data it used.
- The stop-rule figures of the paper-trading test are recorded privately; if they are committed here, they get their own line.

No strategy rules, holdings, picks or return figures are published here. Nothing here is investment advice.
