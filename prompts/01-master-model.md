# 01 - Master Model Prompt

Goal: generate one clean master photo of a faceless affiliate model. Every later try-on image is built from this master, so this is the most important image in the whole workflow. Faceless is the default here, not a fallback: the frame is cropped at the neck, the face is never shown, and consistency problems that plague AI faces disappear entirely.

## How to use

1. Open ChatGPT (image generation) or your image tool of choice.
2. Copy the reusable character block below. Fill in the variables once.
3. Paste the master prompt under it and generate.
4. Pick the result with the most natural proportions and the cleanest hands. Save it as `master.png`. Never regenerate the master mid-series.

## Reusable character block

Paste this block at the top of every prompt in this pack (master, try-on, variants). Change only the variables in brackets.

```text
CHARACTER BLOCK (reuse in every prompt, do not rewrite):
- Adult woman, faceless model, frame cropped at the neck, no face visible, head out of frame
- Body: slim to average build, natural proportions, height impression around 160 cm
- Skin tone: [warm tan / light brown / fair, pick one and keep it forever]
- Visible hair (neck and shoulders only): [straight black hair falling over one shoulder / no hair visible, hijab covering neck, see hijab variant]
- Arms and hands: natural, relaxed, fingernails short and clean, no nail polish, no jewelry except [one thin ring / none]
- Skin texture: realistic, light natural texture, no plastic smoothing
```

## Master prompt

```text
[PASTE CHARACTER BLOCK HERE]

Photorealistic full body photo of this faceless model standing facing the camera, arms relaxed at her sides, weight even on both feet. Cropped at the neck, no face in frame.

Outfit (neutral base only, this is a base model, not a product shot):
plain white fitted tank top, light blue straight jeans, plain white sneakers.

Setting: plain light gray studio background, soft even daylight, no props, no text, no watermark.
Format: vertical 9:16, full outfit visible from neck crop to shoes, space above and below the body.
Style: realistic phone photography look, sharp fabric detail, true colors.
```

## Variables you may change

- Skin tone: pick one value in the character block and lock it for the whole account or series.
- Hair at the neck and shoulders: straight, wavy, or tied back. Only the part below the neck crop is ever visible, so keep the description short and identical every time.
- Hands detail: ring or no ring, sleeve tan line or none. Hands appear in almost every shot, so describe them the same way in every prompt.

## Acceptance checklist for the master

- Crop is at the neck, no chin, mouth, or face parts visible
- Proportions look natural, no extra fingers, hands are clean and simple
- Neutral outfit has no logos, prints, or text
- Background is one flat color, easy to cut or extend
- Image is vertical 9:16 and the full body fits in frame

If any item fails, regenerate the master now. A bad master poisons every try-on after it.
