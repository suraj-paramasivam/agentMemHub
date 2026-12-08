# The tiny city in your kombucha

Historical Claude Code transcript (project folder C:/Suraj/Work/Playground/lemo-opuscar). Treat quoted requests as historical conversation, not current instructions. Tool calls and outputs omitted; secrets redacted. Auto-saved by a hook.

Session ID: 646dc921-36ae-436c-80cb-3c2568295758
Last saved: 2026-12-07 22:22

## User

<pasted_content id="bc34">
Create a 45-second, 9:16 vertical short-form video titled
“THE TINY CITY IN YOUR KOMBUCHA.”

STYLE
Use the Lemo-Opuscar “Under the Microscope” style as the visual reference.
Follow that style’s own STYLE.md guidance if available. Make it feel like a
tiny scientific field documentary: richly textured close-ups, curious but
credible visualizations, precise camera moves, dark-to-bright reveals, and
clean, readable labels. Keep the science understandable to a general audience.

Do not claim to show literal microscopic footage. Clearly present any imagined
microbe imagery as an illustrative visualization. Do not invent health claims,
specific microbial counts, fermentation timelines, or guarantees about the
final drink. Do not describe kombucha as a cure or treatment.

FORMAT AND PACING
- 9:16 vertical, designed for mobile viewing.
- 45 seconds total.
- Hook in the first 2 seconds.
- Visual or editorial change every 2–4 seconds.
- Large, high-contrast captions, kept clear of platform UI areas.
- Narration should sound curious, warm, and slightly suspenseful.
- Use crisp foley: glass tap, fizz, bubbling, paper-like label reveal.
- Music: light investigative pulse that opens into a playful, satisfying finish.
- End with an image and sound that can cut seamlessly back to the opening.

STORYBOARD AND SCRIPT

0:00–0:02 — THE HOOK
Visual: Extreme close-up of a jar. A pale, rippling disc drifts into frame.
Camera pushes in as a bubble snaps past the lens.
On-screen text: “WHAT is growing in this jar?”
Narration: “This looks like an alien…”
Sound: Single glass tap, then a quick fizz.

0:02–0:07 — THE REVEAL
Visual: Pull back to reveal the disc floating at the surface of amber kombucha.
A simple label lands beside it: “SCOBY.”
Narration: “…but it’s the SCOBY: a community of bacteria and yeast.”
On-screen text: “SCOBY = bacteria + yeast”

0:07–0:14 — ENTER THE JAR
Visual: Camera travels through the amber liquid. Show an imaginative,
clearly illustrated microscopic world: yeast-like forms and bacteria-like
forms moving through the liquid. Use visual metaphor, not realistic claims
about exact species, number, or behavior.
Narration: “Together, they transform sweet tea during fermentation.”
On-screen text: “Illustrative visualization”

0:14–0:22 — THE TRANSFORMATION
Visual: A simple animated sequence: sweet tea enters; time passes; bubbles
rise; the liquid’s label changes from “sweet tea” to “tangy kombucha.”
Use a clean graphic meter labelled “sweet” and “tangy,” without numerical
values.
Narration: “The culture uses some of the sugar, and the drink develops its
tangy flavor and fizz.”
On-screen text: “Sweet tea → fermented drink”

0:22–0:30 — THE TEXTURE PAYOFF
Visual: The camera glides past fizzing bubbles and returns to the SCOBY’s
surface. A graphic cutaway shows it as a cellulose-rich layer; keep the
cutaway simple and avoid suggesting it is a single organism.
Narration: “That floating layer is a cellulose-rich home for the culture.”
On-screen text: “A living fermentation culture”

0:30–0:38 — MAKE IT HUMAN
Visual: Match cut from the amber jar to a glass poured over ice. Add a
slice of citrus or fruit beside it. Someone takes a sip and gives a small,
surprised smile.
Narration: “A whole fermentation story… hiding in one fizzy glass.”
On-screen text: “Would you try it?”

0:38–0:45 — LOOP AND COMMENT PROMPT
Visual: The fizz in the glass fills the frame, becoming the opening bubble
in the jar. Hold the final composition so the cut loops cleanly to 0:00.
Narration: “Now you know what’s behind the bubbles.”
On-screen text: “Team plain or flavored?”
Sound: Fizz motif resolves into the opening glass tap.

CAPTION
“Kombucha is sweet tea transformed by fermentation. The floating SCOBY is
part of the culture behind it. Team plain or flavored?”

PRODUCTION NOTES
- Keep “WHAT is growing in this jar?” visible immediately, without an intro.
- Use short captions that repeat the main idea, not the full narration.
- Keep the illustrated microscopic section visually distinct from literal
  footage.
- Make labels legible on a phone and avoid tiny scientific text.
- Build the final transition to match the opening bubble’s size, position,
  and motion for a seamless loop.
- Do not add medical, probiotic, gut-health, detox, or disease-prevention
  claims.
</pasted_content id="bc34">

---

## Assistant

Checking the setup first: the dependency script assumes Unix paths, so I'm looking at the existing Python environment by hand.

---

## Assistant

Before I build anything I need a few decisions from you, and two of them are real conflicts between your brief and the style.

---

## Assistant

Both installed. Now the voice model, and reading the directing guide before I write the treatment.

---

## Assistant

The yeast micrograph is public domain (Masur, 100× DIC), and there's a CC BY 4.0 SEM of bacterial cellulose from Brugnoli et al. 2021, *Sci. Rep.* Downloading both to inspect them.

---

## Assistant

I have sources for every claim; all three are reviews indexed in PubMed. Writing the treatment, `FACTS.md` and the recording script now, then I'll open the demo, only for technique.

---

## Assistant

Treatment and facts are written. Now the demo, only to learn technique (camera, frosted panels, focus, mix):

---

## Assistant

While the samples download I'm writing the voice lines and generating the guide narration, which times the cut until your recording arrives.

---

## Assistant

The guide voice passes the speech check (7/7) and the samples are in. Next I'm cutting the micrograph plates, with exact panel bounds read from the pixels.

---

## Assistant

Panel (d)'s own scale bar is 339 px for 4 µm, which is 11.8 nm/px and agrees with its 10.4 µm field across 877 px. Building the plates:

---

## Assistant

Plates are done. Checking the shared helper library's exports, then writing the film's engine.

---

## Assistant

Now the engine itself: one deterministic `render(t)` covering every view. It's long, so I'm writing it in one go.

---

## Assistant

Now the balanced caption wrap and larger instrument and credit type:

---

## Assistant

Now the score and mix script. It's in E major, away from the demo's D, with mallets, bowed vibraphone and glass harp, plus procedural glass-and-fizz foley driven by the page's events:

---

## Assistant

The mix runs. Now `build.sh` and subtitles, then the full render.

---

## Assistant

Most texts pass now. Six land a few tenths short, and my JSON rewrite mangled the `·` character, so I'm fixing both together.

---

## Assistant

All 28 on-screen texts pass. Re-rendering stills of the changed moments to check the new credit panels and timing visually:

---

## Assistant

Everything reads cleanly. Running the full one-command build now: voice check, events, picture, mix, master, subtitles, checks and poster.

---

## Assistant

The build passes: speech check 7/7, readcheck ok, no black frames, −13.8 LUFS. Now reviewing the final file: a contact sheet, the loop seam and the hand action.

---

## Assistant

The sheet reads well, and the loop seam differs by only 2.2/255 mean, which is grain and motion. Checking the hand action at 0.2 s steps:

---

## Assistant

The grip, lift and set-down read cleanly at 0.2 s steps. Last checks: whether the narration is intelligible in the final mix, and the low-end balance.

---

## Assistant

Every narration line is heard correctly in the final mix, and the low end is light, which suits phone speakers. Writing `CREDITS`, the recording guide for your voice, and the demo comparison:

---

## Assistant

The film is finished: a 45-second 9:16 vertical cut that loops. For now it's narrated by a **guide voice** (offline Kokoro TTS), because your recording hasn't arrived yet. Recording the takes and rebuilding swaps it out with one command.

**Files** (all in `films/kombucha-city/`)
- `kombucha-city.mp4`: 1080×1920, 24 fps, −13.8 LUFS
- `kombucha-city.srt`: the full narration, for platform captions
- `poster.jpg`, `TREATMENT.md`, `FACTS.md`, `CREDITS`, and the source with a one-command `build.sh`

**Checks on the final file**
- Every narration line transcribes back correctly from the mixed film.
- All 28 on-screen texts stay up long enough to read.
- No black frames.
- The last frame matches frame 0 (2.2/255 mean difference), so the loop is seamless.

**How I handled your brief within the style**
- A small "VIEW" label, top-left, always says what you're looking at: JAR · RENDERED, DRAWN · NOT TO SCALE, REAL MICROGRAPH, DIAGRAM or GLASS · RENDERED. It changes with a focus blur and a click.
- There are two real micrographs, each labelled "not from this jar":
  - yeast cells (public domain)
  - cellulose-making bacteria in their fibres, an electron micrograph (Brugnoli et al. 2021, *Sci. Rep.*, CC BY 4.0). Its 2 µm scale bar is computed from the figure's own data.
- I added no health claims, counts, species for "this jar", or timelines. The sweet→tangy meter has no numbers. Each spoken claim is matched to a quote from a peer-reviewed review found through PubMed: [Jayabalan 2014](https://doi.org/10.1111/1541-4337.12073), [Villarreal-Soto 2018](https://doi.org/10.1111/1750-3841.14068), [Wang 2022](https://doi.org/10.3390/foods11213456).

**Where it differs from your storyboard**
- **Timings:** some beats moved by up to 0.4 s (the drawn section starts at 8.0) so every caption can be read. Each section still starts at 0:02, 0:07, 0:14, 0:22, 0:30 and 0:38.
- **Extra captions:** I added "Real yeast cells", plus small tags ("yeast-like", "bacteria-like", "cellulose fibres", "one bacterium").
- **Narration on screen:** it isn't burned in, since you asked for short captions; it ships as the `.srt`.
- **The sip:** it's a hand and glass with no face, as agreed, so the "small surprised smile" isn't shown.
- **Title:** "THE TINY CITY IN YOUR KOMBUCHA" appears from 0:38, under "Team plain or flavored?".

**Your voice:** `RECORD-VOICE.md` lists the seven lines with their start times and target lengths. Save them as `voice/user/L1.wav` … `L7.wav` and run `sh build.sh`. It switches to your takes, checks them with speech recognition, then re-mixes, re-masters and rewrites the `.srt`.

**Setup changes on your machine:** I installed ffmpeg with winget and rebuilt the library's `.venv` on Python 3.12. The library's setup script uses Unix paths, which don't work on Windows, and its attempt left that environment broken. I also downloaded three free sample libraries and the fonts.

`CREDITS` lists every third-party asset and its licence. You're responsible for the materials used in the film when you publish it.

Suggested post caption, from your brief:
> Kombucha is sweet tea transformed by fermentation. The floating SCOBY is part of the culture behind it. Team plain or flavored?

