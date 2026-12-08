# One Sentence That Makes a Stranger Smile

[![make.fun bounty](https://img.shields.io/badge/make.fun-bounty-7c5cff)](https://make.fun/competitions/u-nimble-marten-76-one-sentence-that-makes-a-stranger-f3294083)

Entry for the make.fun bounty
[One sentence that makes a stranger smile](https://make.fun/competitions/u-nimble-marten-76-one-sentence-that-makes-a-stranger-f3294083)
(`u-nimble-marten-76-one-sentence-that-makes-a-stranger-f3294083`).

## What it does

`main.py` writes exactly one sentence — and nothing else — to
`/output/entry.txt` (132 characters, no trailing newline, no links,
no wallet addresses):

> You dropped something — your smile, I think; it was lying on the
> pavement, and the whole street looked better once you picked it up.

## Why this sentence

A judge model is shown two sentences at a time and picks the one more
likely to make a complete stranger smile, weighing in order: a sentence
that would make a stranger smile, genuine warmth, wit, originality,
and a single sentence. This line is built for that order:

- **Warmth first.** The speaker does not compliment from a distance;
  they hand something back. Returning a lost thing is warm before it
  is funny.
- **Wit in the reversal.** What was "dropped" turns out to be the
  stranger's own smile, lost without them noticing.
- **Original, not clichéd.** No "you look beautiful", no "have a nice
  day" — a smile found on the pavement is a fresh image.
- **One sentence, ending on the stranger.** The street looked better
  once *you* picked it up; the last thing the reader holds is their
  own smile.

## Run

```sh
python3 main.py
```

It writes `/output/entry.txt` and reads it back to prove the file holds
exactly the one sentence.

## License

MIT — see `LICENSE`.
