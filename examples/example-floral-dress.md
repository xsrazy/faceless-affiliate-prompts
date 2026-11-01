# Example - Floral Midi Dress (fictional product)

This is a worked example with a fictional product. Replace every detail with your real listing. Nothing here is a real product for sale.

## Input

- Product photo: seller photo of "Contoh Dress Bunga Sinta", a fictional sage green midi dress, small white floral print, short puff sleeves, square neckline, hem at mid calf, no belt.
- Master: `master.png` made with `prompts/01-master-model.md`, warm tan skin, straight black hair over one shoulder.
- Goal: one TikTok Shop video, variant sage green as shown.

## Step 1 - Character block (already locked from the master)

```text
CHARACTER BLOCK (reuse in every prompt, do not rewrite):
- Adult woman, faceless model, frame cropped at the neck, no face visible, head out of frame
- Body: slim to average build, natural proportions, height impression around 160 cm
- Skin tone: warm tan
- Visible hair (neck and shoulders only): straight black hair falling over one shoulder
- Arms and hands: natural, relaxed, fingernails short and clean, no nail polish, no jewelry except none
- Skin texture: realistic, light natural texture, no plastic smoothing
```

## Step 2 - Final try-on prompt (master photo + product photo attached)

```text
[CHARACTER BLOCK ABOVE]

Use the first attached image as the model and body reference. Keep the exact same body, proportions, skin tone, neck crop, and hands.

Use the second attached image as the product reference. Dress the model in this exact product:
- Product: Contoh Dress Bunga Sinta (fictional example)
- Category: dress
- Color that must not change: sage green base
- Pattern or print that must not change: small white floral print, small scale, even spacing
- Details that must stay: square neckline, short puff sleeves, mid calf hem, no belt, no pockets

PRODUCT FIDELITY:
- Copy the product color exactly. Copy the pattern exactly: same motif, scale, spacing, base color.
- Copy construction details exactly. If a detail is unclear, keep it simple instead of inventing one.

Category block, DRESS: full dress visible from neck crop to hem, hem at mid calf, waist seam natural, skirt falls with soft folds, no wind effect.

Scene: model standing facing the camera, full outfit visible, one hand lightly touching the fabric at the hip.
Setting: bright indoor space, soft daylight from the left, plain light background, no text, no watermark.
Format: vertical 9:16, bottom 20 percent of the frame kept as clean empty floor space for a shopping cart overlay.
Photorealistic, sharp fabric texture, true product colors.
```

## Step 3 - Flow motion prompt used

Scene 1 (slow walk) plus Scene 3 (fabric close up), each with the global motion rules from `prompts/04-flow-motion.md`.

## Step 4 - Hook and caption used

Hook: "Lihat bahannya, itu poinnya."

Caption (TikTok):

```text
Contoh Dress Bunga Sinta (example name, fictional)
Midi, lengan puff pendek, motif bunga kecil, persis seperti di video
Cart is below, pick the sage green variant in this video
#tiktokshop #dress #floral #ootd
```

## What was checked before posting

- Print scale in the video matches the product photo (small, not enlarged)
- Hem stayed at mid calf in both clips
- Cart variant equals the sage green variant shown
- AI label on
