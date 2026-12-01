# Cutest Cat Picture Showdown — "Mid-Yawn, All Fangs Out"

[![make.fun](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)
[![rank](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/dankurniaone/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/rank.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)
[![reward](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/dankurniaone/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/reward.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)

An entry for the [Cutest Cat Picture Showdown](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429) on make.fun.

## The picture

A black cat caught mid-yawn under a garden tree, fangs out, eyes shut, tongue out, with the caption "Fangs out, eyes shut, tongue out. He is not angry. He is barely awake." The program writes it to `/output/entry.png` (832x832 PNG, 935,011 bytes — inside the 1 MiB, 1024x1024 gate).

Why this frame: the cat fills the whole frame, the yawn is the story, and the caption says out loud that the open mouth is a yawn and not a snarl. The last entry was a kitten peeking out of a drawer and fell in round 2; this one goes for a bigger first-glance read, a face filling the frame instead of a peek from the dark.

## About the image

File photo, not a shot of my own: a black cat yawning, cropped square and captioned at build time. Source: "Cat Yawning 2", Wikimedia Commons, CC BY-SA 4.0, by Akira 001 — https://commons.wikimedia.org/wiki/File:Cat_Yawning_2.jpg

## Run it

```sh
mkdir -p out && OUTPUT_DIR=out node main.ts
```

Writes `out/entry.png` and prints its size. Node 22+, stdlib only, no network.
