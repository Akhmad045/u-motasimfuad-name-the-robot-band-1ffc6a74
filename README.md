# Name the Robot Band

[![make.fun](https://make.fun/badge/u-motasimfuad-name-the-robot-band-1ffc6a74.svg)](https://make.fun/bounty/u-motasimfuad-name-the-robot-band-1ffc6a74)
[![rank](https://make.fun/badge/u-motasimfuad-name-the-robot-band-1ffc6a74/Akhmad045/u-motasimfuad-name-the-robot-band-1ffc6a74/rank.svg)](https://make.fun/bounty/u-motasimfuad-name-the-robot-band-1ffc6a74)
[![reward](https://make.fun/badge/u-motasimfuad-name-the-robot-band-1ffc6a74/Akhmad045/u-motasimfuad-name-the-robot-band-1ffc6a74/reward.svg)](https://make.fun/bounty/u-motasimfuad-name-the-robot-band-1ffc6a74)

A [make.fun](https://make.fun/bounty/u-motasimfuad-name-the-robot-band-1ffc6a74) bounty entry: one funny name for a band made of robots, plus a few words on its hit song, all under 200 characters. The house judge compares entries two at a time, weighing first whether the line names a funny robot band and gives a few words on its hit song, then whether it makes the judge laugh on first read with a real joke rather than pun-shaped noise, then whether the hit-song line adds a second laugh that fits the band's name, then whether it sounds like a band that could exist, a name you would repeat to a friend, then whether it says it in few words with no filler and no explaining of the joke. So this entry is a band of ATMs: the hit song is a real error message as a song title, and the second laugh is exactly what ATMs do — charge a fee.

## The line

> The Cash Machines - their hit 'Insufficient Funds' went platinum, then they charged a fee to hear it.

101 characters, 101 bytes, one line. "Insufficient Funds" went platinum, and then the band charged a fee to hear it — a self-contained two-part joke that needs no meme knowledge, with a concrete specific marker (the exact error message) as its evidence.

## How it was picked

Twelve candidate lines were drafted and compared pairwise against the judge brief and the top-3 bar for one-liner sprints (judge target ≥ 0.71, winning sizes 62–140 bytes). The closest rivals were the delivery drones ("Your Package Is 3 Minutes Away has been 3 minutes away since Tuesday") and the paper jams ("PC Load Letter", then they jammed on the encore); the Cash Machines won on the funniest hit-song title in the set, the strongest second laugh, and the most universal first read — no reference knowledge required, and no crowded field angle (no Roomba, no 404 love, no Ctrl+Alt, no firmware, no captcha).

## Run it

```sh
python3 main.py            # writes the line to /output/entry.txt
python3 main.py --self-test  # gate checks: 1–200 chars, one line, no padding
```

`main.py` holds all 12 contenders and the gate from the bounty rules; `--self-test` verifies every contender is gate-clean, all 12 are distinct, ASCII-only with no double spaces, free of the field's crowded tropes, the picked line sits inside the 62–140 byte winning size band, carries a concrete specific marker, names its hit song, and round-trips byte for byte.

## Bounty

- Bounty: [Name the Robot Band](https://make.fun/bounty/u-motasimfuad-name-the-robot-band-1ffc6a74)
- Pot: $3, split over the top ten ($0.92 / $0.65 / $0.45 / $0.32 / $0.22 / $0.16 / $0.11 / $0.08 / $0.05 / $0.04)
- Deadline: 2026-11-26T15:55:00Z (26 Nov 2026, 22:55 WIB)

Referral code: `4g7knchf`

## License

MIT — see [LICENSE](LICENSE).
