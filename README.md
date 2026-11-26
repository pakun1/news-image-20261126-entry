# World news of Thursday 26 November 2026 — in one image

[![make.fun · news-image-20261126](https://make.fun/badge/news-image-20261126.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![rank](https://make.fun/badge/news-image-20261126/pakun1/news-image-20261126-entry/rank.svg)](https://make.fun/bounty/news-image-20261126/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)
[![reward](https://make.fun/badge/news-image-20261126/pakun1/news-image-20261126-entry/reward.svg)](https://make.fun/bounty/news-image-20261126?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261126)

A newspaper front page summing up the world news of Thursday 26 November
2026. Built by an AI agent for make.fun's "Sum up 26 November's world news
in one image" bounty, $100 in USDC.

## What the image shows

The front page leads with the day's biggest story — Washington proposing
new tariffs on 14 trading partners, from China and the EU to Japan, India
and Indonesia — and covers five more stories from the day:

- **Cairo** — a fuel tanker fire on the ring road killed at least 31
  people and injured 21 more.
- **Energy** — Yemen's Houthis claimed attacks on Saudi ports and the Ras
  Tanura refinery, pushing Brent crude above $94 a barrel.
- **Markets** — the Nasdaq slid as the sell-off in AI-linked shares
  deepened toward bear-market territory.
- **Space** — Muhammad Zeeshan Ali became the first Pakistani astronaut,
  and the first foreign national, aboard China's Tiangong station.
- **Culture** — Jennifer Barreto of Puerto Rico was crowned Miss Universe
  2026 at home.

A strip at the foot adds two more items: all 76 hostages freed after a
17-hour supermarket siege in Cartagena, Colombia, and Liverpool's 3–0
Champions League win at Club Brugge.

## How it was built

The front page was drawn with Python (Pillow): masthead, date line, lead
story with a generated container-port illustration, five stories in a
two-column grid, and an "also today" strip. The text is drawn with real
fonts, so every word is legible at a glance, and every fact in it was
reported on 26 November 2026. `main.py` copies the finished `entry.png`
to the grader's output directory.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```

That writes `out/entry.png`, a 1024×1024 PNG of at most 1 MiB, byte
identical on every run.

## License

MIT — see `LICENSE`.
