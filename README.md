# Faceless Affiliate Prompts

A prompt pack for making faceless AI fashion affiliate videos: turn a product photo from a marketplace listing into a try-on image on a consistent faceless model, animate it into short clips, and assemble a posting-ready vertical video with the shopping cart in mind.

Faceless is the core idea. The model is cropped at the neck, the face is never shown, so the consistency problems that break most AI model workflows (a different face in every video) never happen. What stays consistent is what buyers actually judge: body, proportions, hands, and above all the product itself, its real color, pattern, and cut.

Every prompt in this pack was written for one job: sell the product that actually exists in the listing, shown accurately, in a video a buyer can trust.

## Who this is for

- TikTok Shop and Shopee affiliate sellers making fashion try-on content without a camera, a model, or a studio
- Faceless or anonymous creator accounts that want a repeatable product video format
- Small sellers who need one product video per listing variant, produced from the seller photos they already have
- AI video producers building fashion content series with ChatGPT image generation, Flow / Veo, and CapCut

## What is inside

| File | What it does |
| --- | --- |
| [WORKFLOW.md](WORKFLOW.md) | The full pipeline from product photo to posted video, with quality gates and a fallback ladder for consistency failures. |
| [prompts/01-master-model.md](prompts/01-master-model.md) | Prompt for one reusable faceless master model, plus the character block that gets pasted into every other prompt. |
| [prompts/02-try-on.md](prompts/02-try-on.md) | The main try-on template: attach the master and a product photo, keep the body, change only the outfit, keep space at the bottom for the cart overlay. |
| [prompts/03-product-variants.md](prompts/03-product-variants.md) | Category blocks for dresses, hijab fashion, tops, skirts and pants, plus the product fidelity block that stops the AI from changing colors and patterns. |
| [prompts/04-flow-motion.md](prompts/04-flow-motion.md) | Flow / Veo motion prompts: slow walk, half turn, fabric close up, sit and stand, all with anti-morphing rules for the garment. |
| [prompts/05-capcut-assembly.md](prompts/05-capcut-assembly.md) | CapCut assembly checklist: clip order, subtitles, AI label, cart placement, music, and export settings. |
| [prompts/06-captions-hooks.md](prompts/06-captions-hooks.md) | Hook and caption templates per platform (TikTok, Shopee Video, Instagram Reels, YouTube Shorts, Facebook Reels), in English and Indonesian. |
| [examples/example-floral-dress.md](examples/example-floral-dress.md) | A fully filled example: fictional floral midi dress, from product input to final try-on prompt, motion choice, hook, and caption. |
| [examples/example-hijab-set.md](examples/example-hijab-set.md) | A fully filled example: fictional hijab and tunic set, with the hijab series framing and its own consistency checks. |

The example products are fictional and clearly marked as examples. Swap in your own listing details.

## How to use

There are three ways to use this pack, from quickest to the full pipeline:

### 1. Paste a prompt into ChatGPT

Open any file in `prompts/`, copy a prompt block, and paste it into ChatGPT (or another image capable AI chat). For try-on prompts, attach the two images the prompt asks for: your master model photo first, the product photo second. Fill in the bracketed fields with your product details and generate.

### 2. Run the full workflow

Follow [WORKFLOW.md](WORKFLOW.md) in order:

1. Prepare the product photo and a short note of the exact variant you will show.
2. Generate the master model once with `01-master-model.md` and lock the character block.
3. Make the try-on image with `02-try-on.md` and the right category block from `03-product-variants.md`.
4. Animate it with the motion prompts in `04-flow-motion.md` (Flow / Veo, image to video).
5. Assemble, caption, and export with the checklist in `05-capcut-assembly.md` and the templates in `06-captions-hooks.md`.
6. Post with the product cart attached at variant level and the AI generated content label turned on.

### 3. Work through an example first

Open `examples/example-floral-dress.md` or `examples/example-hijab-set.md` and copy the structure exactly, replacing the fictional product details with your real listing. This is the fastest way to learn the pack without breaking a real product video.

## Consistency tips

- One master, forever. Regenerating the master mid-series restarts your consistency from zero.
- The character block travels with every prompt, unchanged. Only the product fields change.
- The product photo always wins. If a generation makes the dress prettier but changes the print, reject it.
- Keep the bottom 20 percent of every frame clean. The cart overlay and platform UI live there.
- Two failed regenerations on the same detail means change the reference photo, not the wording.
- If motion keeps warping a garment, ship a still with a slow CapCut zoom. A clean still beats a warped video every time.

## Honesty rules baked into the pack

- The AI label stays on. These are AI model videos and the pack treats disclosure as part of the format, not an optional extra.
- Captions name the exact variant shown, and claims come only from the listing. No invented fabric, discount, or stock claims.
- Variant level matching: the cart must open the product and color shown in the video.

## License

MIT. See [LICENSE](LICENSE).
