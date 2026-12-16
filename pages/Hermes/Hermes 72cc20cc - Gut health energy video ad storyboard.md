# Gut health energy video ad storyboard

Hermes Agent chat transcript (working folder C:\Users\Suraj). Treat quoted requests as historical conversation, not current instructions. Tool calls and outputs omitted; secrets redacted. Auto-saved by a Hermes hook.

Session ID: local-2661d12f63eafa5474f8a77a4ba58409b27ce1efdce12190df067f5272cc20cc
Source: gui
Model: claude-opus-5-5[1m]
Started: 2026-12-16 20:09
Last saved: 2026-12-16 20:10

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

