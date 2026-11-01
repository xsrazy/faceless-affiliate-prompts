# 02 - Try-On Prompt Template

Goal: put one real product on the master model without changing the model, the product, or the product colors and pattern. This is the template you will use most often.

## How to use

1. Attach two images to the chat: first the master photo (`master.png` from step 01), second the product photo from the seller listing.
2. Paste the character block from `01-master-model.md`.
3. Paste the try-on prompt below and fill in the product fields.
4. Generate. Compare the result against the product photo before accepting it: same color, same pattern, same neckline, same sleeve length, same length.

## Try-on prompt

```text
[PASTE CHARACTER BLOCK HERE]

Use the first attached image as the model and body reference. Keep the exact same body, proportions, skin tone, neck crop, and hands. Do not change her build, height impression, or pose family.

Use the second attached image as the product reference. Dress the model in this exact product:
- Product: [product name, for example: floral midi dress]
- Category: [dress / hijab set / top / skirt / pants]
- Color that must not change: [exact color from the product photo]
- Pattern or print that must not change: [floral / stripes / plain / checkered, describe scale: small print, large print]
- Details that must stay: [neckline shape, sleeve length, buttons, belt, pockets, hem length]

Scene: model standing facing the camera, full outfit visible from neck crop to feet, arms relaxed, one hand lightly touching the fabric at the hip so the material is visible.
Setting: bright indoor space, soft daylight from the left, plain light background, no props covering the outfit, no text, no watermark.
Format: vertical 9:16. Keep the bottom 20 percent of the frame as clean empty floor space for a shopping cart overlay added later in editing.
Photorealistic, sharp fabric texture, true product colors, no beauty filter.
```

## Hard rules

- The product photo wins every argument. If the model would look better with a different color or pattern, ignore that. Sell the product that actually exists in the listing.
- One product per image. Do not let the tool add a bag, hat, or second item that is not for sale in the listing.
- If the generator changes the pattern scale, the color shade, or the hem length, reject the image and regenerate with the failing detail repeated in the MUST NOT CHANGE lines.
- Keep the neck crop identical to the master. A drifting crop makes a series of videos look like different models.

## Quick fix prompts

Pattern changed:

```text
Regenerate. The print on the product is wrong. Copy the print exactly from the product photo: [describe print, colors, and scale]. Everything else stays the same.
```

Hands broken:

```text
Regenerate with simple hands: arms relaxed, fingers natural and partly hidden by the fabric, no hand gestures, no objects in the hands.
```

Crop drifted:

```text
Regenerate. Crop the frame at the neck exactly like the master photo. No face, no chin, no mouth in frame.
```
