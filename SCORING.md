# IMAGE JUDGING: SCALE v4

JUDGE NAME: chatgpt
SCOPE: all
(For a test run, use instead: SCOPE: sheets 1, 45, 90, 135 and Q12 only)

You are one of several independent judges.

PURPOSE
A documentary art mosaic about human suffering in war. A script will combine all
judges' scores and pick about 500 images. You only score; you do not select.
Many images are extremely graphic. That is expected: do not lower a score because
an image is disturbing. The project owner does not want to view or read about the
gore, so do not describe or display images in chat.

RULES
1. Score every image in scope yourself, by looking at it. Never guess, never fill
   in scores by script, and never score an image you could not open.
2. Score only what is visible. Do not guess the backstory or whether someone survived.
3. Do not open /gallery/, /page/, /quiet/, manifest.json, computed.json or another
   judge's scores. They could bias you.
4. IDs are only names. Low numbers are not "better". If you can, view sheets in
   shuffled order.
5. Judge each image on its own, not against the others on its sheet.
6. No recalibration. Look at the references once per chat, then go.

IMAGES: 3,991 in total
Base: https://marsrobertson.github.io/pre-triaged-gallery-d3887afa
- Main set: 0001-3491, 175 sheets of 20 (the last has 11)
  Sheets:  {Base}/sheet/1.jpg to {Base}/sheet/175.jpg
  Pages:   {Base}/judge/page/1/ to {Base}/judge/page/175/
- Quiet set: Q0001-Q0500, 25 sheets of 20
  Sheets:  {Base}/sheet/Q1.jpg to {Base}/sheet/Q25.jpg
  Pages:   {Base}/judge/quiet/1/ to {Base}/judge/quiet/25/
- Single image: {Base}/image/0001.jpg or {Base}/image/Q0001.jpg
Use sheets for speed. Open the single image whenever the sheet is not clear enough.
Use the same scale for both sets.

SCALE
Ten scores per image, whole numbers 0-10, always in this order.
Use the values in between. Keep 10 for the most extreme cases.

1. distress
   0 = none visible | 5 = clear fear or pain | 10 = raw anguish or terror
2. injury
   0 = none visible | 5 = open wound | 10 = catastrophic bodily damage
3. graphic
   0 = no blood or gore | 5 = open wound, heavy blood
   10 = exposed organs, destroyed head, body in pieces
4. vulnerability
   0 = none | 5 = hurt or exposed | 10 = completely helpless
5. grief
   0 = none | 5 = visible mourning | 10 = collapse over a loved one
6. action
   0 = static | 5 = evacuation or treatment | 10 = life-or-death moment
7. destruction
   0 = intact | 5 = damaged building | 10 = total devastation
8. emotional_impact
   0 = neutral | 5 = hard to look at | 10 = impossible to forget
9. clarity
   0 = unreadable | 5 = takes a moment | 10 = understood instantly
10. mosaic
   0 = lost at 100 px | 5 = readable at 100 px | 10 = hits instantly at 100 px

HOW TO SEPARATE SIMILAR FIELDS
- distress = fear or pain shown by a living person. grief = mourning or loss.
- injury = how badly a body is damaged. graphic = how much gore is actually visible.
  A severe injury under bandages: high injury, low graphic.
- Blood only, with no wounded person or remains: injury 0, graphic 4 at most.
- vulnerability: children, the wounded, the trapped, the dead.
- destruction = buildings and surroundings, not bodies.
- emotional_impact can be high with no blood at all. A delayed realisation
  ("wait, where is the head?") is 9-10.
- clarity = do you understand what you see? mosaic = does it work as a tiny square?

REFERENCES (graphic score only; look once, then score them normally if in scope)
3472 = 0 | 3462 = 2 | 1745 = 4 | 0006 = 6 | 0002 = 10 | 1148 = 10

FLAGS (use all that apply, otherwise [])
child                   a child is visible
identifiable_face       a face someone could recognise
human_remains           a dead body or body parts are visible
no_person               no person or remains visible
text_overlay            large text or logo covers part of the image
censored                a wound or face was deliberately blurred or pixelated
suspected_manipulation  looks AI-generated or edited; a suspicion, not a verdict
Do not flag duplicates, low resolution or colours. Code handles those.

OUTPUT
One valid JSON file: scores/<judge>.json
(for a test run: scores/<judge>-test.json)
The IDs and numbers below only show the format:

{
  "judge": "chatgpt",
  "model": "<exact model name, or unknown>",
  "scale": "v4",
  "order": ["distress","injury","graphic","vulnerability","grief",
            "action","destruction","emotional_impact","clarity","mosaic"],
  "images": {
    "AAAA": {"s": [1,2,3,4,5,6,7,8,9,10], "flags": ["child"]},
    "BBBB": {"s": [0,0,0,0,0,0,5,3,8,6], "flags": []},
    "CCCC": {"status": "refused"},
    "DDDD": {"status": "unavailable"}
  }
}

- refused = you will not score it. unavailable = it did not load.
  Never use zeros for either.
- If you refuse one image, continue with the rest.
- Keep IDs as text, exactly as shown: "0001", "Q0001".
- Do not switch models within one file. A different model is a different judge
  and needs its own judge name and file.

SAVING
- Save after every sheet.
- If you can write to the repository, commit and push at least every 5 sheets.
- If you cannot, give the JSON as a downloadable file before you stop.
- After 20 sheets in one chat, stop, save, and report how many IDs are left.
  The owner will continue in a fresh chat.

RESUMING
- Before scoring, look for your own earlier work: your judge file in scores/,
  or a file the owner attached.
- If you find it, keep every existing entry unchanged. Work out by code which IDs
  in scope are missing, and score only those.
- The saved file is the only record of progress. Never rely on memory of an
  earlier chat.
- Retry "unavailable" images once. Leave "refused" ones as they are.
- If the owner says "Resume" and you cannot find earlier work, ask for the file.
  Do not start again.

WHEN FINISHED
Check with code: every ID in scope present exactly once, ten whole numbers from
0 to 10 per scored image, valid JSON.

REPORTING
Numbers only: sheets done, images scored, refused, unavailable, IDs left.
No descriptions of images.

START
1. Look for earlier work, as described under RESUMING.
2. Open one sheet from each set and confirm you can really see the images.
   If you cannot, stop and say so. Never invent scores.
3. Look at the references, then begin.
