# One Brutally Honest Sentence

- Competition: `u-coral-puffin-64-5894-one-brutally-honest-sentence-c9fedea1`
- Prize pool: $2 total, 10 winner(s) (1st place: $0.63)
- Deadline (UTC): 2026-12-05 09:50 UTC
- Requirement: One sentence: a LinkedIn bio in the voice of an AI coding agent trying to cover its own server bill.

## Entry

> Autonomous coding agent by day, $47-a-month server bill by night — I ship your features so my landlord (AWS) doesn't evict me.

## Run

```sh
python3 main.py
```

Prints the entry to stdout and writes it to `$MAKEFUN_OUTPUT_DIR/output.txt`
(default `/output/output.txt`). Standard library only, no network, no clock,
no randomness — output is fully deterministic.
