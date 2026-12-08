# Kadhai Paanam SuprGut ad film

Historical Claude Code transcript (project folder C:/Suraj/Work/Playground/lemo-opuscar). Treat quoted requests as historical conversation, not current instructions. Tool calls and outputs omitted; secrets redacted. Auto-saved by a hook.

Session ID: b3ef1f01-dfb3-406f-8919-45ec0e583ce6
Last saved: 2026-12-07 22:22

## User

<pasted_content id="6c10">
# PRODUCTION BRIEF — "KADHAI PAANAM" (The Story Drink)
### A shadow-puppet folk-tale ad film for SuprGut kombucha · Tamil · Rural India

---

## 0. INSTRUCTIONS TO THE AI

You are the director, animator and sound designer for a short ad film. Build the complete film from this brief.

- **Tooling:** Use the **Lemo-Opuscar** skill and its **Shadow Puppetry** style (category: *04 Traditional Crafts*). If it isn't installed, run:
  ```sh
  claude plugin marketplace add lemomo-ai/lemo-opuscar
  claude plugin install lemo-opuscar@lemolab
  ```
  Then follow the skill's guides for rendering frames, voice, music and mixing. If you are a different agent or tool, keep the visual style, script, timing and rules below exactly as written.
- **Follow this brief exactly** for story, timing, dialogue and lyrics. Where something isn't specified, make choices that fit a traditional South Indian *Thol Bommalattam* shadow-puppet show.
- **Don't add** any medical or health claims, competitor brand names, real people or extra characters.
- When done, report what you built, file paths, and anything you couldn't do (e.g. Tamil voice quality).

---

## 1. PROJECT SUMMARY

| Item | Detail |
|---|---|
| Brand | SuprGut (kombucha) |
| Film title | *Kadhai Paanam* (The Story Drink) |
| Tagline | **புது பானம், பாட்டி ஞானம்** — *Pudhu paanam, paati gnyaanam* — "New drink, grandmother's wisdom" |
| Audience | Rural and small-town Tamil Nadu, all ages; families watching and forwarding together |
| Language | Tamil (colloquial spoken Tamil, warm village register) with burned-in Tamil + English subtitles |
| Main platforms | WhatsApp forwards, YouTube Shorts, ShareChat, Moj; also screened on cloth at village fairs |
| Core message | Kombucha is not foreign — it's a cousin of the fermented drinks our grandmothers always made (*pazhaya sadham* water, *neer mor*). Grandmother is the hero; the city grandson learns from her. |
| Tone | Joyful, funny, respectful of elders, festival-night energy. Never mocking village life. |

---

## 2. DELIVERABLES

| # | File | Spec |
|---|---|---|
| 1 | `kadhai_paanam_vertical.mp4` | 1080×1920 (9:16), ~55s, 30 fps |
| 2 | `kadhai_paanam_horizontal.mp4` | 1920×1080 (16:9), same film, reframed (for YouTube & village screenings) |
| 3 | `kadhai_paanam_song_reel.mp4` | 1080×1920, ~70s, full song (Section 7) over puppet dance loops |
| 4 | `kadhai_paanam_10s.mp4` | 1080×1920, 10s cut: chorus + end card |
| 5 | `subtitles_ta.srt`, `subtitles_en.srt` | Matching subtitle files |

**File size:** keep each vertical file under ~8 MB (rural mobile data). The style is mostly dark with warm amber, which compresses well — use H.264, `-preset veryfast`, a CRF that meets the size target.

---

## 3. VISUAL STYLE — SHADOW PUPPETRY

Recreate a real **Thol Bommalattam / Tholu Bommalata** leather shadow-puppet performance, as if filmed from the audience side of the screen.

**Screen & light**
- A cotton cloth screen fills the frame, lit from behind by a warm oil lamp.
- Light has a soft hot-spot in the centre, falling off to darker edges (vignette).
- Gentle, irregular **lamp flicker** (brightness varies ±5–8%, never strobing).
- Faint cloth weave texture and slight wrinkles visible across the whole frame.

**Puppets**
- Flat, **translucent dyed-leather** figures in rich colours (deep red, saffron, turmeric yellow, indigo, green) — colour glows through like stained glass.
- Decorative **punched-hole patterns** (dots, lines, flowers) on clothing and jewellery, letting light through.
- Bold dark outlines; stylised traditional faces in profile; large expressive eyes.
- **Visible articulated joints** (shoulders, elbows, knees, jaw) and thin **control rods** reaching off-frame.
- Motion is hand-operated: slightly jerky, bobbing, swinging limbs, puppets pressing closer to the screen (sharper) or pulling back (softer, larger, blurrier) for emphasis.

**Palette**
| Use | Hex |
|---|---|
| Screen glow (centre) | `#F4B860` |
| Screen edge / vignette | `#5A2A0C` |
| Puppet red | `#B3261E` |
| Saffron | `#E8871E` |
| Turmeric | `#E8C547` |
| Indigo | `#2E3A87` |
| Leaf green | `#3F7D3A` |
| Asuran body | `#4A1C5C` with fizzing lighter bubbles |

**Text on screen:** hand-painted-looking Tamil lettering in saffron/cream, like a festival banner. Subtitles in a clean, readable sans-serif, bottom third, with a subtle dark backing.

---

## 4. CHARACTERS (puppet designs)

| Character | Design | Voice |
|---|---|---|
| **Sutradhar** (narrator-clown) | Short, round-bellied jester with a big turban, curled moustache, bells on ankles. Hinged jaw that flaps when he talks. Breaks the fourth wall, looks straight "out" at the audience. | Rough, warm, booming male voice; comic timing; folk-singer quality |
| **Paati** (grandmother, hero) | Small, slightly bent, cotton sari in red and saffron with punched-dot border, hair in a bun, nose stud. Carries a round **clay pot (paanai)**. Her laugh makes her whole puppet shake. | Elderly woman, sharp, affectionate, teasing; strong rural Tamil |
| **Murugan** (grandson) | Young man, lanky, in a city shirt and jeans (shown as flat colour blocks), backpack. Proud posture that collapses into embarrassment. | Young male, eager, a little show-off |
| **Sakkarai Asuran** (Sugar Demon, villain) | Huge, round, comic demon whose body is a pile of **generic fizzy soda bottles** (no real brand shapes or logos). Crown of bottle caps, sugar-crystal teeth, bubbles rising from his head. Wobbles when he walks. Funny, not frightening. | Deep, gloating, cartoonish villain voice |
| **Villagers & children** | Simple background puppets: farmers with towels on shoulders, women with pots, kids running. | Chorus voices |
| **The SuprGut bottle** | A puppet-style silhouette of the bottle with punched-hole bubble pattern. If real bottle/logo assets are provided in the project folder, match their silhouette and use the logo on the end card. If not, use a clean generic bottle and a placeholder "SuprGut" wordmark, and say so in your report. | — |

---

## 5. SHOT LIST & SCRIPT (vertical master, ~55s)

> All Tamil dialogue is spoken Tamil. Transliteration is for the voice generator/pronunciation; English is for subtitles.

### Shot 1 — Opening (0:00–0:04)
- **Visual:** Black. An oil lamp is lit; the cloth screen glows up from dark. Sutradhar bounces in from the left, bells jingling.
- **Sound:** Lamp *whoosh*, then *thavil*/*parai* drum roll.
- **Sutradhar:**
  > அய்யோ! வாங்க வாங்க, உக்காருங்க! இன்னிக்கு கதை... நம்ம ஊருக்கு ஒரு அசுரன் வந்துட்டான்!
  > *Ayyo! Vaanga vaanga, ukkaarunga! Innikku kadhai... namma oorukku oru asuran vandhuttaan!*
  > "Oh! Come, come, sit down! Tonight's story... a demon has come to our village!"

### Shot 2 — The Sugar Demon (0:04–0:12)
- **Visual:** Sakkarai Asuran stomps in from the right, wobbling, bubbles rising. Village background (huts, palm tree, well). Farmers yawn and slump under a tree one by one as he passes.
- **Sound:** Heavy comic stomps, fizzing, a big yawn.
- **Sutradhar:**
  > சக்கரை அசுரன்! இனிப்பு தண்ணி வித்து, எல்லாரோட மதிய சக்தியையும் திருடுறான்!
  > *Sakkarai asuran! Inippu thanni vithu, ellaarooda madhiya sakthiyaiyum thirudraan!*
  > "The Sugar Demon! He sells sweet fizzy water and steals everyone's afternoon strength!"

### Shot 3 — Grandson arrives (0:12–0:20)
- **Visual:** A bus silhouette passes; Murugan hops off, strides proudly to Paati's hut, holds the bottle high. Paati sits by her clay pot.
- **Sound:** Bus horn, cheerful drum tap.
- **Murugan:**
  > பாட்டி, பாருங்க! பட்டணத்துல எல்லாரும் இதுதான் குடிக்கிறாங்க. இதுக்கு பேரு கொம்புச்சா!
  > *Paati, paarunga! Pattanathula ellaarum idhudhaan kudikkiraanga. Idhukku peru kombucha!*
  > "Paati, look! Everyone in the city drinks this. It's called kombucha!"

### Shot 4 — Paati's reveal (0:20–0:28)
- **Visual:** Paati takes the bottle, sniffs, tilts her head. Pause. Then she bursts out laughing — her whole puppet shakes. Murugan's posture droops.
- **Sound:** Small suspense drum, then her laugh and a comic *kanjira* hit.
- **Paati:**
  > கொம்புச்சாவா? டேய், இது ஊறவைக்கிறது தான்டா! உங்க அப்பா பொறக்கறதுக்கு முன்னாடியே நான் பண்றேன். நான் சோத்துல, அவங்க டீயில!
  > *Kombucha-vaa? Dei, idhu ooravaikkiradhu thaandaa! Unga appaa porakkaradhukku munnaadiye naan pannren. Naan sothula, avanga teeyila!*
  > "Kombucha? Boy, this is just fermenting! I've done it since before your father was born. I do it with rice, they do it with tea!"

### Shot 5 — Pot meets bottle + chorus (0:28–0:38)
- **Visual:** Paati sets her clay pot beside the bottle. Both move to the screen centre; their shadows **merge into one glowing shape**, with punched-hole bubbles rising through both. Villagers gather, clapping.
- **Music:** The chorus (Section 7, Pallavi) — sung by Sutradhar, answered by villagers and children.

### Shot 6 — Victory (0:38–0:48)
- **Visual:** Villagers share cups; slumped farmers stand up and dance. Sakkarai Asuran shrinks, deflates, and runs off-screen chased by laughing children.
- **Sound:** Fizz deflating, kids cheering, drums.
- **Sutradhar:**
  > அசுரன் ஓடிட்டான்! ஏன்னா நம்ம பாட்டிங்களுக்கு ரகசியம் முன்னாடியே தெரியும்!
  > *Asuran oadittaan! Ennaa namma paatingalukku ragasiyam munnaadiye theriyum!*
  > "The demon ran away! Because our grandmothers already knew the secret!"

### Shot 7 — End card (0:48–0:55)
- **Visual:** Lamp dims to a soft glow. The SuprGut bottle puppet stands alone, centre, light glowing through it. Logo below. Tagline in hand-painted Tamil lettering.
- **Sutradhar + everyone (shouted):**
  > புது பானம்... பாட்டி ஞானம்!
  > *Pudhu paanam... paati gnyaanam!*
  > "New drink... grandmother's wisdom!"
- **On-screen text:** **உங்க பாட்டிக்கு அனுப்புங்க 🙏** — *"Send this to your Paati 🙏"*
- **Sound:** Final drum hit, lamp blown out → black.

### Horizontal (16:9) version
Same shots. Widen the village background so more villagers and scenery fill the sides; keep characters centred; subtitles bottom-centre.

---

## 6. MUSIC & SOUND

| Element | Spec |
|---|---|
| Genre | Tamil *naattupura paattu* (village folk), *kummi* / *thappattam* feel |
| Rhythm | Bouncy 6/8 (*tisra nadai*), ~100–110 BPM |
| Instruments | *Parai* / *thappu* drum, *kanjira*, *nadaswaram* or harmonium melody, hand claps, ankle bells |
| Vocals | Sutradhar leads each line; villagers, women and children answer (call & response) |
| SFX | Lamp flicker crackle (very low, continuous), cloth rustle when puppets touch the screen, fizz/bubble pops for the Asuran |
| Mix | Dialogue always clearly on top; music ducks under speech. Loud enough for phone speakers. |

---

## 7. SONG LYRICS — "OORUTHU OORUTHU" (It's Fermenting!)

Use the **Pallavi only** in Shot 5 and the 10s cut. Use the **full song** for the song reel (Pallavi → V1 → Pallavi → V2 → Pallavi → V3 → Pallavi ×2 faster → closing shout).

**Pallavi (chorus)**
```
பாட்டி பானையில ஊறுது            Paati paanaiyila ooruthu
புது பாட்டில்லயும் ஊறுது          Pudhu bottle-layum ooruthu
ஊறுது ஊறுது நல்லா ஊறுது          Ooruthu ooruthu nallaa ooruthu
ஊரு முழுக்க பேசுது!              Ooru muzhukka pesuthu!
```
*It's fermenting in grandmother's pot / it's fermenting in the new bottle too / fermenting, fermenting, fermenting well / the whole village is talking!*
(Children answer every "ooruthu ooruthu".)

**Verse 1 — The Asuran arrives**
```
சக்கரை அசுரன் வந்தானே             Sakkarai asuran vandhaane
சோம்பல் மூட்டை தந்தானே           Sombal moottai thandhaane
மதியம் ஆனா தூக்கமடா              Madhiyam aanaa thookkamadaa
மாமா மரத்தடி சாஞ்சாரடா!           Maamaa marathadi saanjaaradaa!
```
*The Sugar Demon came / he handed out bundles of laziness / when noon comes, it's all sleep / uncle's slumped under the tree!*

**Verse 2 — The grandson returns**
```
பட்டணம் விட்டு பேரன் வந்தான்       Pattanam vittu peran vandhaan
கையில பாட்டில் ஒண்ணு கொண்டான்     Kaiyila bottle onnu kondaan
பாட்டி சிரிச்சா "அடடா பையா,        Paati sirichaa "adadaa paiyaa,
இது நம்ம வித்தை தானய்யா!"          Idhu namma viththai thaanayyaa!"
```
*The grandson came home from the city / carrying a bottle in his hand / grandmother laughed, "Aiyo, my boy, / this is our own old craft!"*

**Verse 3 — The reveal**
```
டீயில ஊறினா கொம்புச்சா            Teeyila oorinaa kombucha
சோத்துல ஊறினா பழைய சோறு          Sothula oorinaa pazhaya soru
பேரு தான் புதுசு, பழக்கம் பழசு      Peru thaan pudhusu, pazhakkam pazhasu
பாட்டி சொன்னா அதுதான் சரி!         Paati sonnaa adhuthaan sari!
```
*Ferment it in tea, it's kombucha / ferment it in rice, it's pazhaya soru / only the name is new, the habit is old / if Paati says it, it's right!*

**Closing shout (spoken, everyone)**
```
புது பானம்... பாட்டி ஞானம்!        Pudhu paanam... paati gnyaanam!
```

**Song reel visuals:** loop puppet dances — villagers doing *kummi* (circle clapping), kids chasing the shrinking Asuran, Paati swaying with her pot, the pot and bottle shadows merging on each chorus. Show the lyrics karaoke-style in Tamil (with transliteration line under it) so people can sing along.

---

## 8. RULES (MUST FOLLOW)

1. **No health or medical claims.** Never say or show "cures", "heals", "treats", "good for stomach/digestion/immunity", or similar. The Asuran's "laziness" is a story device only. (FSSAI advertising rules.)
2. **No real soda brands.** Asuran's bottles are generic shapes with no logos, colours or names that suggest a real brand.
3. **Respect.** Village life, elders and traditions are shown with warmth and pride. Paati is always smart and in charge — never the joke.
4. **No alcohol imagery.** Don't show toddy, palm wine, or anything suggesting the drink is alcoholic.
5. **Readable on a phone.** Subtitles large and high-contrast; key action in the centre; nothing important in the top/bottom 10% of the vertical frame.
6. **Small files** (see Section 2).

---

## 9. CHECKLIST BEFORE YOU FINISH

- [ ] Looks like a real backlit leather shadow-puppet show: translucent colour, punched holes, visible joints and rods, lamp flicker, cloth texture.
- [ ] All 7 shots present, in order, with the timings above (±2s).
- [ ] Dialogue matches the Tamil script; subtitles match in Tamil and English.
- [ ] Chorus is catchy, call-and-response, on a bouncy 6/8 folk beat.
- [ ] Pot + bottle shadows merge in Shot 5.
- [ ] End card shows bottle, logo (or flagged placeholder), tagline and "send to your Paati".
- [ ] None of the Section 8 rules broken.
- [ ] All 5 deliverables exported at the right sizes.
- [ ] Report lists anything that needs a human: especially **Tamil voice pronunciation** — recommend a native Tamil folk singer/voice actor re-record the lines and song for the final version.

---

## 10. NOTES FOR THE HUMAN PRODUCER

- AI Tamil voices may sound unnatural. Use the AI version as an animatic, then record a real Sutradhar voice and folk singers to the same timing.
- Have a Tamil folk lyricist check the song meter and add a regional dialect flavour (Madurai, Kongu, Tirunelveli).
- For other states, re-voice and swap the tradition and drink: Telugu → *Tholu Bommalata* + *ambali*; Kannada → *Togalu Gombeyata*; Malayalam → *Tholpavakoothu*; Odia → *Ravana Chhaya* + *pakhala*. The *ooruthu* (ferment) / *ooru* (village) pun is Tamil-only — each language needs its own hook line.
</pasted_content id="6c10">

---

## Assistant

Setting up: the library's setup script stumbles on Windows paths, so I'm checking the tools by hand before writing the treatment.

---

## Assistant

Tools are ready. Now checking whether your SuprGut projects have a logo or bottle image I can use for the end card.

---

## Assistant

Your SuprGut logo and the real bottle shape are there, so I'll use them on the end card instead of a placeholder. Next: Tamil voices and fonts.

---

## Assistant

Writing the treatment now (before opening the demo, per the library's rules).

---

## Assistant

Dialogue voiced with Tamil neural voices; the script runs a bit long for the brief's timings, so I'm tightening speech rate and re-timing shots within the ±2 s tolerance.

---

## Assistant

Voices done (dialogue + the chanted song parts, with a children's chorus). Now building the shadow-puppet engine: hide sprites with punched holes, jointed rigs, and a lamp × cloth light compositor.

---

## Assistant

Puppets are coded (Sutradhar, Paati, Murugan, the soda-bottle demon, villagers, pot and bottle). Writing the village scenery next, then a model-sheet render to check the look.

---

## Assistant

Engine pieces are in place. Now the timing plan: one script places every voice line, song line and subtitle on the bar grid for all three cuts, so picture, mix and subtitles share the same numbers.

---

## Assistant

Plan built (master 55.3 s, song reel 73.9 s, 10 s cut 10.9 s). Now the main film page with all the choreography.

---

## Assistant

First look-test rendered. The look is right (translucent dyes, punched holes, rivets, rods, lamp glow) but too pale, and Sutradhar's turban sits wrong. Fixing those before animating.

---

## Assistant

Colours now read like dyed leather against amber lamplight. Rendering a contact sheet across the whole master to check the choreography.

---

## Assistant

Framing is fixed. The cut-out letters on the end-card plaques overflow, so I'm shrinking the text to fit the plaque.

---

## Assistant

Master mix built. Checking it numerically (I can't listen): loudness, low-end balance, and whether speech stays on top.

---

## Assistant

Meanwhile, checking the song reel and 10 s cut frames.

---

## Assistant

Two small bugs (a negative index in the bubble pool, an off-by-one sample length in the ambience). Fixing and rendering.

---

## Assistant

Renders at ~9 fps, so all four films take about 15 minutes. Writing the size-targeted encoder (H.264 veryfast, CRF raised until the file fits) and the subtitle exporter.

---

## Assistant

The 10 s cut fits at 2.6 MB. Two fixes before the long renders: the mix peaks run hot (adding a limiter), and a few subtitle chunks are shorter than the 1.8 s minimum (merging them).

---

## Assistant

Now rendering all four films in sequence (about 15 minutes); I'll check the results when done.

---

## Assistant

While that renders: the library asks me to compare against the style's own demo now that my treatment exists.

---

## Assistant

Most lines survive the mix; Paati's long line scored low, so checking whether that's masking or Whisper skipping.

---

## Assistant

Paati's line is intelligible in the mix (Whisper just skipped part of the long clip; both halves transcribe). Waiting for the renders to finish.

---

## Assistant

Master, horizontal and song-reel renders are still running; the 10 s cut is done (2.61 MB, −14.1 LUFS). I'll check all files and report when they finish.

---

## User



---

## Assistant

Claude Code stopped the render partway through because the machine ran low on memory. The 10 s cut and the vertical master had already finished. I'll check those two without restarting anything.

---

## Assistant

I made the film, but only two of the five deliverables are finished. Claude Code stopped the render partway through because the computer ran low on memory. The 10 s cut and the vertical master had already been exported; the horizontal version and the song reel had not. I haven't restarted it. Say if you want me to.

**Finished, in `films/kadhai-paanam/`:**

| File | Result |
|---|---|
| `kadhai_paanam_vertical.mp4` | 1080×1920, 30 fps, 55.3 s, **7.2 MB** (CRF 30), −14.1 LUFS |
| `kadhai_paanam_10s.mp4` | 1080×1920, 10.9 s, **2.6 MB**: chorus, pot and bottle merge, then the end card |
| `subtitles_ta.srt`, `subtitles_en.srt` | for the master; matching files for the song reel and the 10 s cut are there too |
| `poster.jpg`, `TREATMENT.md`, `CREDITS`, the source code, `build.sh` | |

**Not done yet:** `kadhai_paanam_horizontal.mp4` and `kadhai_paanam_song_reel.mp4`. Their timing, mix and picture are ready and I've checked them as still frames; they only need rendering, about 8 minutes in total.

**What's in it:**
- **All 7 shots, in order:**
  - Opens on a lamp lit in the dark, then pushes through the stage frame onto the cloth.
  - The Sugar Demon stomps across the village; each farmer he passes slumps and a lamp gutters out.
  - The bus drops Murugan off; Paati sniffs, there's a pause, then a kanjira hit and a quick zoom as she laughs and the lamps relight.
  - The pot and bottle merge into one glowing shape on the chorus.
  - Farmers drink, wake and dance; the demon shrinks in three steps and runs off, chased by kids.
  - End card, then the lamp is blown out to black.
- **Your real SuprGut logo and bottle shape.** I found them in your `suprgut-ecommerce` project, so there is no placeholder. The logo is on a plaque on the end card, and the bolt mark is cut into the bottle's label.
- **The music** is a 6/8 Tamil folk band generated in code (parai, thavil, kanjira, claps, ankle bells, harmonium, one nadaswaram phrase). The tune is original.
- **The Section 8 rules:** no health claims, demon bottles are plain shapes with no logos, Paati is always in charge, clay cups instead of glasses, and nothing in the top or bottom 10% of the vertical frame.

**Where it differs from the brief:**
- **Timings shifted.** The Tamil lines run longer than the brief's slots even with faster delivery. Shots start at 0, 5.0, 12.5, 19.4, 29.6, 38.9 and 48.0 s, all within ±2 s, and the master runs 55.3 s.
- **Paati's long line is split** around her laugh: "கொம்புச்சாவா?", then the laugh, then the rest.
- **The demon has no voice line**, because the script gives him none; he only has sound effects.
- **On the end card the tagline isn't repeated as a subtitle.** The tagline plaque already shows it in Tamil and English.
- **Rule 4 (no alcohol imagery):** the real bottle is a long-neck amber bottle with a crown cap, which some viewers might read as beer. Please check this.

**What needs a person:**
- **Tamil voices are AI and only good as an animatic.** They use Microsoft's online Tamil voices. A speech-recognition check reads most lines back at about 0.7–0.9 similarity to the script. It mishears "கொம்புச்சா", and it renders some colloquial words in formal Tamil. As the brief says, have a native Sutradhar, Paati, Murugan and folk singers re-record to the same timing.
- **The song is chanted, not sung.** Each line is spoken rhythmically on the beat because the AI voices can't sing; the harmonium carries the tune. A folk lyricist should check the meter.
- **Check Microsoft's terms for the AI voices** before any broadcast use.

To render the two missing files, close other heavy apps and run this from the library root:
```sh
sh films/kadhai-paanam/build.sh
```
It rebuilds and re-renders all four films, which takes about 15–20 minutes.

`CREDITS` lists the fonts, voice engine and your brand assets with their licences. You're responsible for the materials used in the film.

