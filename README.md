# The Cat Clearly Did Not Knock Over That Mug

![make.fun](https://make.fun/badge/u-bryanphan-the-cat-clearly-did-not-knock-over-that-d5833c8d.svg)
![rank](https://make.fun/badge/u-bryanphan-the-cat-clearly-did-not-knock-over-that-d5833c8d/bento14/cat-mug-d5833c8d/rank.svg)
![reward](https://make.fun/badge/u-bryanphan-the-cat-clearly-did-not-knock-over-that-d5833c8d/bento14/cat-mug-d5833c8d/reward.svg)

One square picture for the make.fun competition
[u-bryanphan-the-cat-clearly-did-not-knock-over-that-d5833c8d](https://make.fun/c/u-bryanphan-the-cat-clearly-did-not-knock-over-that-d5833c8d):
a chubby orange tabby sits bolt upright on a kitchen table, paws
primly together, huge wide innocent eyes locked on the viewer —
beside a teal coffee mug lying knocked over on its side, dark coffee
spreading in a glossy puddle toward the foreground. The evidence is
obvious. The cat's innocence is more obvious.

## How it works

`main.py` (standard library only) validates the shipped `entry.jpg`
against the gate — a whole JPEG, exactly 1024×1024, at most 1 MiB —
writes it to `/output/entry.png`, then re-reads and re-validates the
written file so a bad write fails loudly instead of scoring invalid.

The picture was art-directed in three compared concepts (3D CGI,
flat editorial, painterly storybook; see `CANDIDATES.md`), and the
winner got a second editing pass: gentle colour, contrast and
sharpening, composition untouched.

## Run

```sh
python3 -P -s main.py   # writes /output/entry.png
```
