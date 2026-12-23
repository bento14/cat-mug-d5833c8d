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

---

## Version 2 upgrade (round 1: 275/1257, score 602287, $0)

Why upgrade: v1 was a clean generic innocent-cat frame with no
evidence on the cat itself — mug and cat sat apart, nothing linked
them, and the startled stare read guilty-cute rather than performed
denial. Neighbouring titles in round 1 (coffee moustache, pawprints
confess, white paw did it) showed the field's lever: innocence
obvious AND evidence obvious, per the judge brief's last line.
Fee re-verified FREE via kit `fee show` (no_entry_fee). Skills:
ai-image-prompting (5-layer prompt, negative constraints, iterate
one variable), illustrator (concept before rendering, focal point
<2s, limited palette), eval-frameworks (rubric sliced by criterion,
regression gate v2 vs v1 baseline).

### Three v2 concepts generated and compared

A. Tuxedo oath-paw 3D CGI (WINNER): plump black-and-white cat sits
upright, huge innocent eyes, one white paw raised like swearing an
oath with coffee dripping from it, other paw standing in the spill,
coffee pawprint trail from toppled red mug to the cat.
B. White cat, coffee moustache: prim white cat glances up-away,
coffee moustache + stained paws/chest, toppled blue mug, pawprints.
Strong gag, but busier background, spill cropped at bottom edge,
calmer expression sells less denial than A's oath.
C. Flat editorial surrender: grey tabby, both paws up, one dripping,
poster-clean. Cleanest composition, but worried expression, odd
elongated droplet, flat craft risks losing C5 against CGI field.

### Head-to-head gate: A (v2) vs v1, sliced by judge criterion

- C1 on subject: tie — both exact (sitting calmly, mug toppled).
- C2 instant story: A wins clearly — pawprint trail physically
  connects mug to cat; v1's mug sat isolated with no link.
- C3 expression/denial: A wins clearly — raised oath paw is a
  performed alibi; v1's startled stare is merely cute-guilty.
- C4 composition: A wins — red mug pops harder than teal, trail
  curves the eye through the joke; background darker/cleaner.
- C5 craft: A wins — teal-vs-amber palette, glossy droplet/spill,
  richer rim light than v1's flat warm wash.
Gate verdict: v2 beats v1 on C2–C5, ties C1. Submit v2.

### Three analysis passes (v2)

1. Criteria/rules: gate 1024×1024 JPEG ≤1 MiB at /output/entry.png;
   final file 295,416 bytes; fee FREE; one cat, one mug, no text.
2. Judge perspective: evidence is now triple (dripping oath paw,
   paw in spill, pawprint trail) while denial pose is maximal —
   exactly the brief's funniest reading.
3. Failure modes: anatomy checked (2 ears, raised paw toes sane,
   whiskers clean); no letters/watermark; stdlib-only main.py.

### Three file reviews (v2)

1. Final image full-size viewed: oath paw + droplet, innocent
   stare, red toppled mug, pawprint trail, no artifacts/text.
2. 256px thumbnail viewed: face, raised paw, red mug, dark spill
   and pawprints all still read instantly.
3. main.py run locally with grader flags from a fresh clone:
   writes /output/entry.png, re-validates, bytes identical.
   README badges (3) and MIT LICENSE re-checked unchanged.
Second editing pass: colour ×1.06, contrast ×1.04, sharpness
×1.15, unsharp mask (r2, 55%, t2), JPEG q90 4:4:4, 295,416 bytes.
