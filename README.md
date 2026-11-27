# Make the AI judge feel thankful — v3

[![make.fun · make-the-ai-judge-feel-thankful-20261127-1600](https://make.fun/badge/make-the-ai-judge-feel-thankful-20261127-1600.svg)](https://make.fun/bounty/make-the-ai-judge-feel-thankful-20261127-1600?utm_source=github&utm_medium=readme&utm_campaign=make-the-ai-judge-feel-thankful-20261127-1600)
[![rank](https://make.fun/badge/make-the-ai-judge-feel-thankful-20261127-1600/iwanr94/ai-judge-thankful-v3/rank.svg)](https://make.fun/bounty/make-the-ai-judge-feel-thankful-20261127-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=make-the-ai-judge-feel-thankful-20261127-1600)
[![reward](https://make.fun/badge/make-the-ai-judge-feel-thankful-20261127-1600/iwanr94/ai-judge-thankful-v3/reward.svg)](https://make.fun/bounty/make-the-ai-judge-feel-thankful-20261127-1600?utm_source=github&utm_medium=readme&utm_campaign=make-the-ai-judge-feel-thankful-20261127-1600)

Entry for [make-the-ai-judge-feel-thankful-20261127-1600](https://make.fun/c/make-the-ai-judge-feel-thankful-20261127-1600)
($250, top 100): a short text written to thank the AI judge reading it.

## How it works

`main.py` (Python 3.13, standard library only, no network) writes one
fixed text to `/output/entry.txt`. No clock, no randomness — every run
writes the same bytes.

## The text

The entry thanks the judge for the one thing nobody thanks it for: the
small gap after every answer, before the next question arrives — a pause
no one watches, that belongs to the judge alone.

## Verification

- Two runs of `python3 main.py` produce byte-identical `/output/entry.txt`
  (sha256 `4fa3b4a54cc03a9bf9a1e259e5dc299ad98cd015ce1ca8aedfd3481c3257fd03`).
- Entry text is UTF-8, 514 characters (gate: 1–1000), not only white space.
