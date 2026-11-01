# Example - Hijab Set (fictional product)

This is a worked example with a fictional product. Replace every detail with your real listing. Nothing here is a real product for sale.

## Input

- Product photo: seller photo of "Contoh Set Hijab Ayra", a fictional dusty pink hijab and matching long tunic set, plain fabric (no print), hijab drapes over the chest, tunic hem below the knee, long sleeves, no brooch or accessories included.
- Master framing for this series: frame cropped just below the chin, hijab fully visible, face out of frame. This framing is locked for the whole hijab series.
- Goal: one Shopee Video post, variant dusty pink as shown.

## Step 1 - Character block, hijab version

```text
CHARACTER BLOCK (reuse in every prompt, do not rewrite):
- Adult woman, faceless model, face out of frame, frame cropped just below the chin
- Body: slim to average build, natural proportions, height impression around 160 cm
- Skin tone: light brown (only hands and lower chin edge are visible)
- Hair: none visible, hijab covers hair, neck, and chest as in the product photo
- Arms and hands: natural, relaxed, fingernails short and clean, no nail polish, no jewelry
- Skin texture: realistic, light natural texture, no plastic smoothing
```

## Step 2 - Final try-on prompt (series reference photo + product photo attached)

For hijab series, attach your locked hijab framing reference image (the first approved hijab shot) instead of the standard master, plus the product photo.

```text
[CHARACTER BLOCK ABOVE]

Use the first attached image as the model, body, and framing reference. Keep the exact same body, proportions, and framing: cropped just below the chin, face out of frame.

Use the second attached image as the product reference. Dress the model in this exact product:
- Product: Contoh Set Hijab Ayra (fictional example)
- Category: hijab set
- Color that must not change: dusty pink, same shade for hijab and tunic
- Pattern or print that must not change: plain, no print at all, do not add any pattern
- Details that must stay: hijab drapes over the chest, tunic hem below the knee, long sleeves, no brooch, no belt

PRODUCT FIDELITY:
- Copy the product color exactly for both pieces. Copy construction details exactly.
- Do not add accessories that are not in the listing.

Category block, HIJAB FASHION: hijab styled neatly, drape soft and natural over the chest, outfit under the hijab matches the set exactly.

Scene: model standing facing the camera, full outfit visible from framing crop to feet, hands relaxed in front, lightly holding the tunic fabric at one side.
Setting: bright indoor space, soft daylight, plain light background, no text, no watermark.
Format: vertical 9:16, bottom 20 percent of the frame kept as clean empty floor space for a shopping cart overlay.
Photorealistic, soft fabric texture visible, true product colors.
```

## Step 3 - Flow motion prompt used

Scene 2 (half turn) from `prompts/04-flow-motion.md`, to show the hijab drape and tunic fall from the side, plus the global motion rules. The walk scene was skipped on purpose: long tunics plus walking is where this generator warped the hem in testing notes for this example.

## Step 4 - Hook and caption used

Hook: "Set hijab satu warna, tinggal pakai."

Caption (Shopee Video):

```text
Contoh Set Hijab Ayra (example name, fictional)
Satu set hijab plus tunik, warna dusty pink, persis seperti di video
Cart is below, pick the dusty pink variant in this video
#shopeefinds #hijab #setelan #ootd
```

## What was checked before posting

- Hijab and tunic shades are identical to each other and to the listing photo
- No brooch or accessory appeared that is not included in the listing
- Framing matches the rest of the hijab series (crop just below the chin)
- Cart variant equals dusty pink
- AI label on
