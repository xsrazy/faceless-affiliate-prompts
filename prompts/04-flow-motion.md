# 04 - Flow / Veo Motion Prompts

Goal: turn a finished try-on image into a short vertical video clip in Flow (Veo) without warping the product. Image to video only: always start from your approved try-on image, never from a text-only prompt, so the product stays anchored to the reference frame.

## Global motion rules (add to every prompt)

```text
GLOBAL MOTION RULES:
- Subtle, slow, realistic motion only. This is a product showcase, not a dance video.
- The garment must not change: no color shift, no pattern movement, no morphing fabric, no new details appearing.
- The model's body and proportions stay fixed. No growing, shrinking, or limb warping.
- Camera is almost still: very slow push in or a locked frame. No fast pans, no spins, no zoom jumps.
- Duration: one simple action per clip, 4 to 8 seconds.
- Vertical 9:16, same framing as the source image, face stays out of frame.
```

## Scene 1 - Slow walk

```text
[GLOBAL MOTION RULES]
The model walks slowly toward the camera, three small steps, arms relaxed, fabric moving naturally with each step. She stops facing the camera for the last second. Background stays still.
```

Use for: dresses, skirts, pants, full outfits. The walk shows drape and length better than any static pose.

## Scene 2 - Half turn

```text
[GLOBAL MOTION RULES]
The model turns slowly to her left, about half a turn, pauses one second to show the side silhouette, then turns back to face the camera. Movement is smooth and unhurried, skirt or fabric follows the turn naturally without swirling.
```

Use for: dresses, hijab sets, wide leg pants. Shows side fit and fabric fall.

## Scene 3 - Fabric detail close up

```text
[GLOBAL MOTION RULES]
Slow camera push in from full body to a close up of the fabric at the hip and waist area. One hand gently smooths the fabric once so the texture and print are clearly visible. Then the camera holds still. No face enters the frame during the push in.
```

Use for: printed dresses, knit tops, textured fabrics, any product where the material is the selling point.

## Scene 4 - Sit and stand

```text
[GLOBAL MOTION RULES]
The model sits down slowly on a simple chair, smooths the garment once over her lap, then stands back up and faces the camera. One continuous calm motion, no rush, garment stays neat and unchanged.
```

Use for: pants, skirts, office style outfits, anything where buyers wonder how it looks sitting down.

## If Veo morphs the product anyway

1. Shorten the action. Replace a walk with a weight shift from one foot to the other.
2. Remove hand contact with the fabric. Hands near prints are where morphing starts.
3. Regenerate from the same source image, do not chain a clip from a clip.
4. If a category keeps failing, ship the still image with a CapCut slow zoom instead (see `05-capcut-assembly.md`). A clean still beats a warped video.
