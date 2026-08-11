# Yarn count

Finishing the job started at 12:44 AM: every felt yarn ball in the photo is now dotted.

**Total: 248 yarns**

| Who | Dots | Color |
|---|---|---|
| sourick (before falling asleep) | 149 | blue |
| finished off | 99 | green |

- `yarn_dotted.png` — the photo with all 248 balls dotted (blue = original, green = new)
- `yarn_dotted_tally.png` — same image with the tally caption
- `yarn_positions.json` — pixel coordinates of every dot (`blue` = original marks, `new` = added marks)

Method: color-segmented the felt balls (yellow / rust / grey) inside the pit region,
detected the existing blue marks, split smeared marks, verified every region of the
pile visually at high zoom, and dotted each unmarked ball once.

Note: sourick claimed 153 — 149 distinct blue marks are detectable; a few overlapping
smears likely account for the difference.
