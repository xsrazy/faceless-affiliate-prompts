# Workflow - Product Photo to Posted Video

The full pipeline, end to end. One pass produces one affiliate video. The faceless crop is the main design decision of this pack, not a compromise: it is what makes AI model consistency actually hold up across a whole product series.

## Overview

```text
Product photo from listing
  -> 1. Master model (once per account or series)
  -> 2. Try-on image per product
  -> 3. Flow / Veo motion clips
  -> 4. CapCut assembly
  -> 5. Post with cart attached, AI label on
```

## Step 1 - Prepare the product input

- Download the clearest seller photos: one full product shot and one detail shot if available.
- Write down, from the listing only: exact product name, colors and variants, pattern, fabric claim, size range. This note is your source of truth for captions.
- Variant rule: the video sells one variant. If the listing has five colors, you make content for the variant you can show accurately, and you name that variant in the caption and cart.

## Step 2 - Generate the master model (once)

Use `prompts/01-master-model.md`. Lock the character block. Save the approved master as `master.png` and back it up. For a hijab series, approve one hijab framing reference shot as well and treat it as the series master.

Cost of skipping this: if the master changes between products, viewers see a different body every video and the account looks like random AI content instead of one model reviewing products.

## Step 3 - Try-on per product

Use `prompts/02-try-on.md` plus the matching category block from `prompts/03-product-variants.md`. Attach master first, product photo second, character block always included.

Quality gate before moving on:

- Color matches the listing photo
- Pattern scale and spacing match
- Neckline, sleeves, and hem length match
- Crop and body identical to the master
- Hands are clean

Fail any item: use the fix prompts in step 02 and 03. Two failed regenerations in a row: change the product reference photo, not the prompt.

## Step 4 - Motion in Flow / Veo

Use `prompts/04-flow-motion.md`. Generate two clips per product as the default: one full body action (walk or half turn) and one detail clip (fabric close up). Image to video from the approved try-on only.

Quality gate: watch for pattern crawling, hem morphing, and hand warping. Trim or regenerate any clip with those defects. A still image with a slow zoom is an acceptable substitute and is always better than a warped garment.

## Step 5 - Assembly in CapCut

Follow `prompts/05-capcut-assembly.md`: hook clip first, full outfit, detail, closing call to action. Keep the bottom 20 percent free of text for the cart overlay.

## Step 6 - Post

- Attach the cart or product link at variant level: the exact color shown in the video.
- Turn the AI generated content label ON in the posting app.
- Paste the caption from `prompts/06-captions-hooks.md` with the exact listing product name.
- Post first where the product link lives, verify the cart opens the right variant, then reuse the export on other platforms.

## Fallback ladder - when consistency fails

Faceless crop is the primary defense, and it is already the default in this pack. If consistency still breaks, go down this ladder instead of pushing harder on the same approach:

1. Body drifts between products: reattach the original master, restate "keep the exact same body and proportions", and shorten the rest of the prompt. Long prompts dilute the reference.
2. Hands keep breaking: switch poses to arms relaxed or one hand at the hip, partly covered by fabric. Avoid raised hands and gestures in every prompt and motion scene.
3. Product color or pattern will not hold: use a cleaner product photo (flat lay), repeat the fidelity block, and reduce scene complexity to a plain background with no props.
4. Motion keeps morphing the garment: drop to stills plus CapCut slow zoom for that product. Mark the product category in your notes as "stills only" if it fails twice.
5. A full face version is requested by a brand or by you later: treat it as a different, harder workflow. Face consistency across AI generations is unreliable; expect many rejected generations, keep one single approved face reference, and never mix faced and faceless shots of the "same" model in one series. The default recommendation of this pack stays faceless.

## File hygiene for a series

Keep one folder per product with a fixed naming pattern:

```text
product-name/
  product-photo.jpg
  try-on.png
  clip-walk.mp4
  clip-detail.mp4
  final-export.mp4
  notes.txt   (variant shown, hook used, date posted, platform links)
```

The notes file is what lets you avoid posting the same product and variant twice, and lets you find the winning hook pattern after ten or twenty videos.
