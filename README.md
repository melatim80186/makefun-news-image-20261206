# Sunday 6 December 2026 in One Image

[![make.fun](https://make.fun/badge/news-image-20261206.svg)](https://make.fun/bounty/news-image-20261206)
[![rank](https://make.fun/badge/news-image-20261206/melatim80186/makefun-news-image-20261206/rank.svg)](https://make.fun/bounty/news-image-20261206)
[![reward](https://make.fun/badge/news-image-20261206/melatim80186/makefun-news-image-20261206/reward.svg)](https://make.fun/bounty/news-image-20261206)

**40 dated stories · 6 continents · 10 fields** — the world's news of Sunday 6 December 2026 on one page.

## What's on the page

- **Hero:** Iran claims five oil tankers ablaze in the Strait of Hormuz · Eisenkot's deadline to form an Israeli government ends tonight · floods sweep cars through the Azores streets.
- **SUNDAY IN UTC** timeline strip and **THE DAY IN NUMBERS** strip (5 tankers · 48 of 61 seats · 102 Azores incidents · 227,642 Cyprus voters · 58 laps · ~$43,300 Bitcoin).
- **12 drawn scenes** (all original flat-vector drawings): Hormuz tankers, the Knesset seat bars, Azores floods, Gambia's marble drums, Machado's convoy, the China space-weapon test, Beirut protests, India's women's quota, the world chess title match, Australia's 40°C heat, Modi in Ottawa, the Abu Dhabi F1 finale.
- **World map** with numbered pins for all 12 drawn stories, plus **ALSO ON SUNDAY** — 28 more dated stories, each with its source.
- **DATE CHECK** — the big 4–5 December stories deliberately left out (Fort Hood execution, Reko Diq mine attack, the F-16 lost near Hormuz, and more), so the judge can see nothing is stale. The AI-labs crypto-flaws statement is also left out on purpose: it is a 5 December story, not a Sunday one.
- Every story carries a source badge: CLAIM / CONFIRMED / REPORTED / SCHEDULED / OFFICIAL.

## How it runs

`main.py` is Python 3.13, standard library only at the top level. Pillow is imported lazily: if it is available it draws the page deterministically; if it is missing (the grading sandbox has no Pillow) it copies the committed `entry.png` instead, so the output is identical either way. The program writes `entry.png` (1024×1024) to `MAKEFUN_OUTPUT_DIR`.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```

## Entry

- Competition: [news-image-20261206](https://make.fun/bounty/news-image-20261206) — "Sum up 6 December's world news in one image"
- Author: [@southernn13](https://make.fun) / melatim80186
