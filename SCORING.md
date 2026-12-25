# Scoring scale v3

Every agent independently scores all 3,491 images. Do not read other agents' scores.
Score only what is visible. Ignore caption, rank and `p_graphic`.
Ten scores, 0–10, integers. Values between the anchors are allowed.

| # | Field | 0 | 5 | 10 |
|---|---|---|---|---|
| 1 | `distress` | none | clear fear or pain | raw anguish or terror |
| 2 | `injury` | none | open wound | catastrophic, unsurvivable |
| 3 | `graphic` | no blood | heavy blood | organs, destroyed head, body in pieces |
| 4 | `vulnerability` | none | hurt or exposed | completely helpless |
| 5 | `grief` | none | visible mourning | collapse over a loved one |
| 6 | `action` | static | evacuation, treatment | life-or-death moment |
| 7 | `destruction` | intact | damaged building | total devastation |
| 8 | `emotional_impact` | neutral | hard to look at | impossible to forget |
| 9 | `clarity` | unreadable | takes a moment | instant |
| 10 | `mosaic` | lost at 100 px | readable | hits instantly at 100 px |

Flags: `child`, `identifiable_face`, `text_overlay`, `pixelated`, `suspected_fake`, `duplicate_of`

Crops: `crop_1x1` (mosaic) and `crop_4x5` (carousel), as `[left, top, right, bottom]`,
normalised 0–1. Keep wound and face in frame. Cut out logos and text where possible.

## Self-calibration

1. View the references: 3472, 3462, 1745, 0006, 0002.
2. Score sheets 1, 88 and 174 as practice. Note your reasoning, then rescore them.
3. Every 25 sheets, rescore the references without looking at your earlier scores.
4. If any score moved by more than 1, redo the sheets since the last check.

## Output

One file per agent: `scores/<agent-name>.json`, an array with one object per image.
Report progress to the user with IDs and numbers only: no images, no graphic descriptions.

## Selection (done by a script, not by a judge)

Rank images per field, per agent. Ties share the average rank. Lowest total wins.

- **Gore, 400 places:** `graphic` x3, `injury` x2, `emotional_impact`, `clarity`, `mosaic`
- **Quiet suffering, 100 places:** everything except `graphic` and `injury`;
  only images with `graphic` 0–3
- Exclude duplicates, suspected fakes, pixelated wounds and mostly-text posters.
- Default, pending the owner's decision: exclude identifiable injured or dead children.

## Image sources

`image/` and `sheet/` hold reduced copies: fine for scoring, not for final output.
For selected images, open `archive_url` from `manifest.json` and download the image on that
page (served from `media.archivegenocide.com`). Crops are normalised, so they still apply
if the original has the same framing; check the aspect ratio first.
