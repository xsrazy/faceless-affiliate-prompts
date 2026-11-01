# 03 - Product Category Variants

Goal: adapt the try-on template in `02-try-on.md` per product category. Each category has its own failure modes. Use the base try-on prompt, then add the category block for your product.

## Universal product fidelity block

Add this block to every variant prompt. It exists because image models love to "improve" products, and an improved product is a wrong product. A buyer who receives a different shade or print will return the item and blame your video.

```text
PRODUCT FIDELITY (do not skip):
- Copy the product color exactly from the product photo. No lighter, darker, warmer, or cooler version.
- Copy the pattern exactly: same motif, same scale, same spacing, same base color.
- Copy construction details exactly: neckline, sleeve length, cuff, buttons, zipper, belt, pockets, pleats, hem length and shape.
- Fabric look must match the photo: matte stays matte, satin sheen stays subtle, knit texture stays visible.
- If a detail is unclear in the product photo, keep it simple instead of inventing a new detail.
```

## Variant A - Dress

```text
Category block, DRESS:
Full dress visible in one frame from neck crop to hem, hem ends at [above knee / midi, mid calf / maxi, ankle]. Waist seam and skirt drape natural, skirt falls straight with soft folds, no wind effect, no lifted hem. Show the back silhouette slightly by turning the model 15 degrees only if a second angle shot is requested, otherwise straight facing camera.
Watch out for: shortened or lengthened hem, changed neckline, added belt that is not in the listing.
```

## Variant B - Hijab fashion

Use this block together with the character block adjusted for hijab: no hair visible, hijab covers hair, neck, and chest area as in the product photo.

```text
Category block, HIJAB FASHION:
Model wears the hijab from the product photo, styled neatly, covering hair and neck fully, drape falls over the chest to [length from photo]. Fabric drape soft and natural, no pins or accessories that are not in the listing. The outfit under the hijab matches the product set exactly: [tunic / dress / separate top and skirt, colors from photo].
Cropped at the top of the hijab or full hijab in frame, but no face visible: frame starts just above the chin line is NOT allowed, crop so the face is fully out of frame or covered by framing from the nose up out of frame.
Watch out for: hijab color drifting to a nearby shade, added brooch or inner cap color change, outfit color swapped with hijab color.
```

Note: for hijab sets, define the frame in your prompt as "frame cropped just below the chin, hijab fully visible, face out of frame" if you want the hijab shape readable. Keep that framing identical across the whole series.

## Variant C - Tops (blouse, shirt, knit, t-shirt)

```text
Category block, TOP:
Frame from neck crop to mid thigh so the full top and its hem are visible. Pair with the neutral light blue jeans from the master unless the listing sells a set. Sleeves shown fully: [short / three quarter / long], cuffs and buttons copied from the photo. Tuck state must match the listing style: [untucked / front tuck], do not change it.
Watch out for: sleeve length changes, invented chest pocket or logo, hem cropped out of frame.
```

## Variant D - Skirts and pants

```text
Category block, SKIRT OR PANTS:
Frame the full garment from waist to hem, model wearing a plain white fitted top so all attention is on the product. Skirt: pleats, flare, and hem shape copied from the photo, length [midi / maxi]. Pants: cut copied exactly [straight / wide leg / culottes], crease and pocket details from the photo, hem ends at [ankle / full length].
Watch out for: wide leg turned into straight cut, pleats disappearing, waistband style change (elastic vs button).
```

## Color and pattern rescue prompt

If the generated image changes the product anyway, do not start over. Reply in the same chat:

```text
The garment color or pattern is wrong. Regenerate the same image and copy the product in the attached product photo pixel for pixel in color, pattern scale, and details. Keep the model, pose, background, and framing exactly the same.
```

If it fails twice in a row, switch the product photo to a cleaner seller photo (flat lay or the clearest on-model listing photo) and run the try-on again.
