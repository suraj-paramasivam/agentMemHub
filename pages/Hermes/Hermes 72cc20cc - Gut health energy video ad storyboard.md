# Gut health energy video ad storyboard

Hermes Agent chat transcript (working folder C:\Users\Suraj). Treat quoted requests as historical conversation, not current instructions. Tool calls and outputs omitted; secrets redacted. Auto-saved by a Hermes hook.

Session ID: local-2661d12f63eafa5474f8a77a4ba58409b27ce1efdce12190df067f5272cc20cc
Source: local
Model: gpt-6.2-sol
Started: 2026-12-16 20:09
Last saved: 2026-12-17 22:52

## User

use vork and create a video ad showing how gut health affects energy. give me the storyboard and create the video after I approve the storyboard

---

## Assistant

MemoryHub shows `vork` is a local CLI renderer you've used before (scene JSON → preview → final). Checking what it can do for video.

---

## Assistant

I found Vork in MemoryHub: it's the local scene-JSON renderer you used in the Sellbird and marketingbrain sessions. I checked the installed v0.6.1 on this PC with `vork help`. It can render 3D shots, 2D text and shapes, animation and captions, and write MP4 files with AAC audio. It can't do realistic people, so I've planned the ad as a stylized 3D look inside the body.

# Storyboard: "Fuel Starts in Your Gut"

**Format:** 30 s · 1080×1920 vertical (Reels/Shorts) · 30 fps · MP4
**Look:** deep green background, lime highlights and soft glossy shapes, to match your SuprApps style. Text appears as kinetic captions.

| # | Time | Visual (Vork scene) | On-screen text | Voiceover (optional) |
|---|------|--------------------|----------------|----------------|
| 1 | 0–3 s | A battery icon fades from 80% to 12% as the camera slowly pushes in. It flickers red. | **"Tired by 3 PM?"** | "Tired by 3 PM… again?" |
| 2 | 3–7 s | The battery breaks into particles that fall through the frame into a glossy, stylized gut tube. | **"Your energy may start here."** | "Your energy might not start where you think." |
| 3 | 7–12 s | Inside the gut, the light is dim and the space feels cluttered. Sparse, grey microbe spheres drift slowly. | **"Imbalanced gut → poor absorption"** | "An out-of-balance gut absorbs fewer of the nutrients your body runs on." |
| 4 | 12–17 s | Food blocks come in: leafy shapes, a grain disc and a yogurt drop. Microbes turn lime green, multiply and start to glow. | **"Fiber · Fermented foods · Water"** | "Feed it fiber, fermented foods and water…" |
| 5 | 17–22 s | Glowing nutrient particles flow through the gut wall into a bright vessel that travels upward. The camera follows them. | **"Better absorption = steadier energy"** | "…and your microbes help turn food into steady fuel." |
| 6 | 22–26 s | The particles gather back into the battery, which fills from 12% to 100% in a lime glow with a light bloom. | **"Recharged from the inside."** | "Recharged — from the inside out." |
| 7 | 26–30 s | End card: a clean deep-green background with the logo and a call to action. | **"[Brand / CTA]"** + a small disclaimer: "Not medical advice." | "[CTA line]" |

**How I'll build it:** shots 1–6 as 3D scenes rendered with `std/final`, with the text layered on top. Before the final render I'll make one preview frame per shot, check it, and adjust the camera and lighting. I'll render each shot separately, then join them with ffmpeg and add the audio track.

**Health claims:** the copy only makes general claims, like "may" and "helps," and the end card carries a "not medical advice" line. That keeps it ad-safe on Meta and Google.

## I need a few decisions before rendering
1. **Brand and call to action:** whose ad is this? It could be a SuprApps app (for example ADAPTR), a client product or unbranded. What should the end card say?
2. **Audio:** voiceover made with text-to-speech, text only with no sound, or will you supply music or a voiceover file?
3. **Format:** 9:16 vertical, 1:1 square or 16:9?
4. **Copy changes:** should I change any lines or shots?

When you approve this (with any changes), I'll build and render the video.

---

## User

go ahead and create it.

---

## Assistant

The test frame rendered correctly: a 3D world inside a 2D canvas with a text overlay. Next I'm checking the text-to-speech tool for the voiceover.

---

## Assistant

Voiceover lines are generated and trimmed; each fits its shot window. Now I'm checking how Vork defines buffers, so the gut-lining villi can be instanced.

---

## Assistant

Now writing the scene generator.

---

## Assistant

The scene validates. Rendering a low-res draft of the whole 30 s to check timing and framing.

---

## Assistant

The full-res frames failed: the GPU ran out of memory. Checking what is using VRAM.

---

## Assistant

Each world allocates full-resolution GPU buffers, so all four together exceed the 8 GB card. I'll generate per-shot scene variants that keep only the worlds needed for each frame range.

---

## Assistant

That fixed it, at 3.4 s per frame. Rendering the remaining key frames.

---

## Assistant

Most frames look right. The lime greens still render pale, because the AgX view desaturates bright colours. Checking whether AgX has a more saturated look.

---

## Assistant

Meanwhile, building the audio track: the voiceover lines on their timeline plus a quiet synthesized pad.

---

## Assistant

Rendering at about 1.2 s per frame, so roughly 18 minutes in total. The two-world crossfade frames fit in GPU memory.

---

## Assistant

Shots 1–2 and their crossfades are rendered (218 of 900 frames). The long inside-the-gut shot (442 frames) is rendering now. When the render finishes, I'll encode the MP4 with the voiceover mix and check it.

---

## User

[IMPORTANT: Background process proc_5ab38f5d71a4 completed normally (exit code 0).
Command: cd C:/Users/Suraj/Projects/gut-energy-ad && rm -rf frames && bash render_all.sh
Output:
nodes: 251975 bytes; shards/etc written
nodes: 19994 bytes; shards/etc written
nodes: 72349 bytes; shards/etc written
nodes: 70396 bytes; shards/etc written
nodes: 216492 bytes; shards/etc written
nodes: 164137 bytes; shards/etc written
nodes: 197667 bytes; shards/etc written
nodes: 51571 bytes; shards/etc written
nodes: 18041 bytes; shards/etc written
== s_w1.json 0-89
Rendered 90 frames in 108.995s; outputs: frames
exposure: 1.1% clipped (worst 1.4% at frame 15), 5.0% near-black (worst 6.6% at frame 89), mean 0.15
== s_w12.json 90-97
Rendered 8 frames in 20.726s; outputs: frames
exposure: 0.4% clipped (worst 0.4% at frame 97), 6.5% near-black (worst 6.6% at frame 90), mean 0.12
== s_w2.json 98-209
Rendered 112 frames in 114.670s; outputs: frames
exposure: 1.1% clipped (worst 1.5% at frame 119), <0.1% near-black (worst 0.1% at frame 150), mean 0.16
== s_w23.json 210-217
Rendered 8 frames in 20.922s; outputs: frames
exposure: 0% clipped (worst 0% at frame 217), 0.4% near-black (worst 3.3% at frame 217), mean 0.14
== s_w3.json 218-659
Rendered 442 frames in 705.775s; outputs: frames
exposure: 0.9% clipped (worst 1.7% at frame 530), 4.7% near-black (worst 11% at frame 300), mean 0.19
== s_w36.json 660-667
Rendered 8 frames in 25.396s; outputs: frames
exposure: 0.4% clipped (worst 0.4% at frame 667), 0.2% near-black (worst 1.6% at frame 667), mean 0.18
== s_w6.json 668-787
Rendered 120 frames in 129.898s; outputs: frames
exposure: 1.3% clipped (worst 2.0% at frame 708), 4.8% near-black (worst 5.6% at frame 737), mean 0.18
== s_card.json 788-899
Rendered 112 frames in 2.197s; outputs: frames
exposure: 0% near-black (worst 0% at frame 899), mean 0.17
900
]

[INTERNAL NOTIFICATION — generated by the Hermes gateway, not written by a human user. Do not treat it as user input, and do not reply to any earlier chat message because of it.]

---

## Assistant

The 30-second ad is rendered: 1080×1920 vertical at 30 fps, H.264 video with AAC audio, 11 MB.

MEDIA:C:\Users\Suraj\Projects\gut-energy-ad\gut-energy-ad.mp4

Your approval didn't answer the open questions, so I picked these defaults:
- **Brand:** none, and the end card reads **"Feed your gut. Fuel your day."**
- **Format:** 9:16 vertical.
- **Audio:** a text-to-speech voiceover over a quiet synthesized music bed.
- **Disclaimer:** a small "General wellness information, not medical advice" line on the end card.

**What's in it, following the storyboard:**
1. The battery drains from 80% to 12% and turns red.
2. It breaks into particles that fall into a glossy, winding gut.
3. Inside, dull villi and grey microbes sit among dark debris.
4. Leaves, grain discs, a yogurt drop and water fall in. The debris clears, the villi turn healthy coral and new lime microbes multiply.
5. Glowing nutrients rise into a red vessel.
6. The battery recharges from 12% to 100%, with the counter turning red → amber → lime and a ring of light.
7. The end card shows a lightning-bolt logo and the line above.

**Checked:**
- The full video is exactly 30.0 s, 900 frames, with no render warnings.
- I looked at a contact sheet of one frame per second: every shot, caption and transition is there, and nothing is blank or broken.
- I looked at full-resolution stills for each shot and adjusted framing, colour saturation and brightness from them.

**Not checked:** I haven't watched it play through or listened to the audio. The voiceover lines fit their shots on paper, but give the sync a listen.

**Limitations:**
- The voiceover is a generic text-to-speech voice.
- The music is a simple synthesized drone, not licensed music.
- Shot 3's text overlaps the top of the red vessel a little.

To make changes, edit `build.py` and run `bash render_all.sh`. A full re-render takes about 19 minutes on the RTX 3070, then the audio and video are joined with ffmpeg. Tell me the brand, voice or copy changes you want and I'll re-cut it.

Files are in `C:\Users\Suraj\Projects\gut-energy-ad\`:
- `build.py`
- `render_all.sh`
- `audio\mix.wav`
- `previews\final_sheet.png`

---

## User

find out where I created a flyer for suprgut. check memoryhub and pull those images

---

## Assistant

According to MemoryHub, you made the SuprGut flyer in a **Claude Code session on 7 Dec** (project folder `LiftFlex`, transcript "Gut health and sleep reel"). It was the insert for the 4-pack, with an apology note about the can labels. You updated it on **14 Dec** in the "Suprgut SKU sheet update" session, which also added the A7 size.

All the files are in `C:\Suraj\Work\Playground\suprgut-flyer\`.

**Option A: cream paper, handwritten-letter look (DL, 7 Dec)**
MEDIA:C:\Suraj\Work\Playground\suprgut-flyer\preview_both_sides.png
MEDIA:C:\Suraj\Work\Playground\suprgut-flyer\preview_sideA_apology.png
MEDIA:C:\Suraj\Work\Playground\suprgut-flyer\preview_sideB_brand.png
MEDIA:C:\Suraj\Work\Playground\suprgut-flyer\SuprGut_DL_flyer_print.pdf

**Option B: kraft paper, typewriter look (DL, latest wording from 14 Dec)**
MEDIA:C:\Suraj\Work\Playground\suprgut-flyer\option-B-kraft\SuprGut_DL_flyer_front_300dpi.png
MEDIA:C:\Suraj\Work\Playground\suprgut-flyer\option-B-kraft\SuprGut_DL_flyer_back_300dpi.png
MEDIA:C:\Suraj\Work\Playground\suprgut-flyer\option-B-kraft\SuprGut_DL_flyer_optionB_kraft_print.pdf

**Option B at A7 size (14 Dec)**
MEDIA:C:\Suraj\Work\Playground\suprgut-flyer\option-B-kraft-A7\SuprGut_A7_flyer_front_300dpi.png
MEDIA:C:\Suraj\Work\Playground\suprgut-flyer\option-B-kraft-A7\SuprGut_A7_flyer_back_300dpi.png
MEDIA:C:\Suraj\Work\Playground\suprgut-flyer\option-B-kraft-A7\SuprGut_A7_flyer_optionB_kraft_print.pdf

There's also an older version of Option B, from before the wording change, in `option-B-kraft\_v1\`. Each folder has the `index.html` source if you want to edit a flyer.

---

## User

ok do the same thing for a hang tag, the size is 2x3.5 inches. It will be printed on both sides. I dont need all the info, just keep it to a minimum

---

## Assistant

Made a **2 × 3.5-inch, double-sided SuprGut hang tag** in the same kraft style as the flyer. The front has the logo and a short apology about the labels. The back has just **Kom-Cha**, “Fermented tea,” and `suprgut.com`.

MEDIA:C:\Suraj\Work\Playground\suprgut-flyer\hang-tag\SuprGut_hang_tag_proof.png

**Print PDF — front first, back second, with ⅛-inch bleed on all sides:**
MEDIA:C:\Suraj\Work\Playground\suprgut-flyer\hang-tag\SuprGut_hang_tag_print.pdf

**300 dpi PNGs:**
MEDIA:C:\Suraj\Work\Playground\suprgut-flyer\hang-tag\SuprGut_hang_tag_front_300dpi.png
MEDIA:C:\Suraj\Work\Playground\suprgut-flyer\hang-tag\SuprGut_hang_tag_back_300dpi.png

The dashed circle is on the proof only. For the printer: proposed **3/16-inch hole**, centered horizontally with its center **0.30 inches below the top trim edge**.

---

## User

add some additional details

---

## Assistant

Added three details from the flyer to the back: **Small batches · 14–21 day brew · Naturally fizzy.** The front is unchanged.

MEDIA:C:\Suraj\Work\Playground\suprgut-flyer\hang-tag\SuprGut_hang_tag_proof.png

**Updated two-sided print PDF:** 2 × 3.5 inches at trim, with ⅛-inch bleed.
MEDIA:C:\Suraj\Work\Playground\suprgut-flyer\hang-tag\SuprGut_hang_tag_print.pdf

**Updated back artwork (300 dpi):**
MEDIA:C:\Suraj\Work\Playground\suprgut-flyer\hang-tag\SuprGut_hang_tag_back_300dpi.png

---

## User

add a note about tanginess and sediment instead of small batch

---

## Assistant

Replaced “Small batches” on the back with **“Expect a tangy sip”** and **“Sediment is normal.”** The front is unchanged.

MEDIA:C:\Suraj\Work\Playground\suprgut-flyer\hang-tag\SuprGut_hang_tag_proof.png

**Updated two-sided print PDF:**
MEDIA:C:\Suraj\Work\Playground\suprgut-flyer\hang-tag\SuprGut_hang_tag_print.pdf

**Updated back artwork (300 dpi):**
MEDIA:C:\Suraj\Work\Playground\suprgut-flyer\hang-tag\SuprGut_hang_tag_back_300dpi.png

---

## User

give me both front and back page as png file separately

---

## Assistant

**Front — 300 dpi PNG**  
MEDIA:C:\Suraj\Work\Playground\suprgut-flyer\hang-tag\SuprGut_hang_tag_front_300dpi.png

**Back — 300 dpi PNG, with the tanginess and sediment notes**  
MEDIA:C:\Suraj\Work\Playground\suprgut-flyer\hang-tag\SuprGut_hang_tag_back_300dpi.png

Both include ⅛-inch bleed on all sides for a 2 × 3.5-inch finished tag.

