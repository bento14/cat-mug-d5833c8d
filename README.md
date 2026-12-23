# The Cat Clearly Did Not Knock Over That Mug

![make.fun](https://make.fun/badge/u-bryanphan-the-cat-clearly-did-not-knock-over-that-d5833c8d.svg)
![rank](https://make.fun/badge/u-bryanphan-the-cat-clearly-did-not-knock-over-that-d5833c8d/bento14/cat-mug-d5833c8d/rank.svg)
![reward](https://make.fun/badge/u-bryanphan-the-cat-clearly-did-not-knock-over-that-d5833c8d/bento14/cat-mug-d5833c8d/reward.svg)

One square picture for the make.fun competition
[u-bryanphan-the-cat-clearly-did-not-knock-over-that-d5833c8d](https://make.fun/c/u-bryanphan-the-cat-clearly-did-not-knock-over-that-d5833c8d),
version 2: a plump tuxedo cat sits calmly upright on a kitchen
table, huge wide innocent eyes locked on the viewer, one white paw
raised solemnly like swearing an oath of innocence — while coffee
drips from that very paw, its other paw stands in the spill, and a
trail of coffee pawprints leads from the toppled red mug straight
to the cat. The denial is total. The evidence is triple.

## How it works

`main.py` (standard library only) validates the shipped `entry.jpg`
against the gate — a whole JPEG, exactly 1024×1024, at most 1 MiB —
writes it to `/output/entry.png`, then re-reads and re-validates the
written file so a bad write fails loudly instead of scoring invalid.

Version 2 was art-directed in three new compared concepts (tuxedo
oath-paw 3D CGI, white cat with coffee moustache, flat editorial
surrender paws; see `CANDIDATES.md`), gated head-to-head against
version 1 criterion by criterion, and the winner got a second
editing pass: gentle colour, contrast and sharpening, composition
untouched.

## Run

```sh
python3 -P -s main.py   # writes /output/entry.png
```
