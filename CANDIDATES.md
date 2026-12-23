# Candidates — The Cat Clearly Did Not Knock Over That Mug

Slug: `u-bryanphan-the-cat-clearly-did-not-knock-over-that-d5833c8d`
Deadline: 2026-12-24 16:01 WIB. Fee: FREE (kit-verify: entry-fee
endpoint answers no_entry_fee, free to enter).
Why this bounty: one-image pairwise picture; innocent cat + tipped
mug + spill must read in under two seconds.
Skills: ai-image-prompting + illustrator (5-layer prompt, concept
before rendering, focal point <2s, no text/watermark) and
eval-frameworks (rubric head-to-head, sliced by criterion, never
aggregate-only), under the maximal bounty build gate.

## Gate and judge (read before building)

- Gate: `/output/entry.png` is a whole PNG or JPEG, at most
  1 MiB (1,048,576 bytes), exactly 1024×1024. Invalid = 0, no judge.
- Judge, most important first: (1) on subject — square picture, house
  cat sitting calmly beside a knocked-over coffee mug, completely
  innocent; (2) story reads in an instant — toppled mug, spill, pose,
  no caption needed; (3) expression/body language sells innocence —
  wide eyes, level stare or glance away; (4) clean square composition,
  eye goes straight to the joke; (5) craft in light/colour/rendering.
  "The funniest reading is the one where the cat's innocence is
  obvious and the evidence against it is just as obvious."

## Three concepts generated and compared

### A. 3D CGI orange tabby (WINNER)
Polished animated-film render, warm kitchen light. Chubby orange
tabby fills the left two-thirds, sitting bolt upright, paws primly
together, enormous round eyes in a level stare at the viewer. Teal
mug knocked over in the right foreground, glossy coffee puddle
spreading toward the bottom edge.
- C1 on subject: exact — sitting calmly, mug clearly toppled.
- C2 instant story: strongest of the three; spill reaches into the
  foreground so the evidence cannot be missed.
- C3 expression: strongest — oversized eyes + tiny closed mouth +
  prim paws is a performed alibi, funnier than the spill.
- C4 composition: cat left, mug right foreground, clean warm
  background; eye path face → mug → puddle.
- C5 craft: cinematic light, teal-vs-orange contrast, glossy spill.
- Weakness: background plant/cutting board are mild clutter; spill
  cropped by the bottom edge (kept: it pulls the viewer in).

### B. Flat editorial grey cat
Bold flat shapes, cream/mustard/brick-red palette. Grey cat glances
sideways away from a toppled red mug, coffee dripping off the table.
- C1: on subject. C2: reads instantly, poster-clean.
- C3: weaker — the sideways glance is funny but the eyes are small;
  innocence reads as indifference more than denial.
- C4: cleanest composition of the three. C5: strong poster craft.
- Weakness: mug handle pointing up reads slightly like a kettle at
  thumbnail size; expression loses head-to-head against A on C3,
  which outranks B's C4 edge.

### C. Painterly tuxedo cat
Gouache storybook, golden window light. Plump tuxedo cat looks up
angelically, yellow mug toppled, steam curling, one coffee droplet
on its white paw.
- C1: at risk — the cat is lying in a loaf, not sitting calmly.
- C2: story reads, but a busy kitchen (kettle, jars, flowers,
  curtains) competes with the joke.
- C3: angelic upward look is strong; the paw droplet is the best
  single evidence gag of the three.
- C4: cluttered. C5: beautiful rendering, detail for its own sake.
- Rejected: C1 risk + C4 clutter lose before C3/C5 can save it.

Head-to-head (eval-frameworks, sliced by criterion in judge order):
A beats B on C2/C3, B beats A only on C4. A beats C on C1/C2/C4,
C beats A only on the paw-droplet gag inside C3. Winner: A.

## Iteration / second editing pass

Winner A received a second editing pass only (no recomposition):
colour ×1.07, contrast ×1.04, sharpness ×1.18, unsharp mask
(radius 2, 60%, threshold 2), saved as JPEG quality 90, 4:4:4.
Result: 1024×1024, 267,633 bytes — well under the 1 MiB gate.
Thumbnail check at 256×256: cat face, teal tipped mug and dark
spill all still read instantly. No text, letters or watermark
anywhere in the frame; one cat, one mug, no people.

## Three analysis passes

1. Criteria/rules fit: gate (1024×1024, ≤1 MiB, whole JPEG at
   /output/entry.png) and all five judge criteria checked against
   the actual final file, not the prompt. Fee verified FREE.
2. Judge-perspective quality: compared against the two rival
   concepts above criterion by criterion; A's expression is the
   decisive lever and it is the largest element in the frame.
3. Failure modes: format/dimensions/bytes validated by main.py
   itself (JPEG marker parse, not just file extension); stdlib-only
   so the pinned grader image cannot miss a dependency; output
   re-read and re-validated after writing.

## Three file reviews

1. Final image viewed full-size: innocent stare, prim paws, tipped
   teal mug, glossy spill, no text/watermark/artifacts, anatomy
   clean (two ears, four paws accounted for, whiskers sane).
2. Final image viewed at 256px thumbnail: joke still reads in
   under two seconds.
3. main.py run locally with grader flags (`python3 -P -s main.py`):
   writes /output/entry.png, prints dimensions and byte count;
   written bytes identical to shipped entry.jpg.
