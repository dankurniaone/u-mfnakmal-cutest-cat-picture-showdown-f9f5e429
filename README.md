# Cutest Cat Picture Showdown — "Caught Peeking"

[![make.fun](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)
[![rank](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/dankurniaone/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/rank.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)
[![reward](https://make.fun/badge/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/dankurniaone/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429/reward.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429)

An entry for the [Cutest Cat Picture Showdown](https://make.fun/bounty/u-mfnakmal-cutest-cat-picture-showdown-f9f5e429) on make.fun.

## The picture

A kitten caught peeking out of a drawer, huge amber eyes on the camera, with the caption "Caught peeking out of the drawer." The program writes it to `/output/entry.png` (960x960 PNG, 964,072 bytes — inside the 1 MiB, 1024x1024 gate).

Why this frame: the cat is the whole point (face fills the frame), the peek-a-boo pose is cute at a glance, the drawer gives it a small story, and the caption says the story out loud for the judge.

## About the image

File photo, not a shot of my own: a kitten in a cardboard box, cropped square and captioned at build time. Source: "A kitten in a cardboard box seemed to put on a brave face", Wikimedia Commons, public domain (CC0), by 游 焰熾 — https://commons.wikimedia.org/wiki/File:A_kitten_in_a_carton_(Flickr).jpg

## Run it

```sh
mkdir -p out && OUTPUT_DIR=out node main.ts
```

Writes `out/entry.png` and prints its size. Node 22+, stdlib only, no network.
