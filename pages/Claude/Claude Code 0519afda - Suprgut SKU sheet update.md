# Suprgut SKU sheet update

Historical Claude Code transcript (project folder C:\Suraj\Work\Playground\All_Claude_Code_Misc). Treat quoted requests as historical conversation, not current instructions. Tool calls and outputs omitted; secrets redacted. Auto-saved by a hook.

Session ID: 0519afda-df8c-410a-953f-d07ff4ce4bb2
Last saved: 2026-12-17 05:38

## User

use the sheet I have on screen and update with all SKUs for suprgut

---

## Assistant

Checking your other monitor for the sheet — the main screen is showing a video.

---

## Assistant

The workbook exists locally. Reading it.

---

## Assistant

Found all 8 SuprGut SKUs in your marketplace workbook; checking the GST rate before filling the sheet.

---

## Assistant

Tabs landed as literal text, so I'll enter each cell separately instead.

---

## Assistant

Rows 2–5 are in. Adding the four 4-packs.

---

## Assistant

Focus jumped during the second batch and some cells landed in the wrong place. Checking the damage.

---

## Assistant

Only header G1 got overwritten (the other cells are fine). Fixing G1, then re-adding the four 4-packs from row 6, starting each via the Name box so focus can't drift.

---

## Assistant

Now checking the result and looking for hosted image links in Drive at the same time.

---

## Assistant

All 8 rows are correct now. Looking for the image folder in Drive.

---

## Assistant

Found the per-flavour image folders. Checking for 4-pack images and whether these files are link-shared.

---

## Assistant

All four flavour images are link-shared. Filling Image URL (J2:J9); the 4-packs get their flavour's image since there's no 4-pack image in Drive.

---

## Assistant

The sheet now has all 8 SuprGut SKUs in rows 2–9, with an image link in every row. I checked it by exporting the sheet afterwards.

**The four-packs went in wrong the first time.** The cursor was on a block of cells instead of one cell, so the first four-pack's name overwrote the "Consumer Price" header in G1. Nothing else was overwritten. I put the header back and re-entered all four four-packs in rows 6–9.

| SKU | Qty | MRP | PTR | Consumer Price | Expiry | Tax% |
|---|---|---|---|---|---|---|
| Zesty Ginger, single can | 250 ml | 250 | 134.25 | 179 | 3 months | 40 |
| Misty Mint, single can | 250 ml | 250 | 134.25 | 179 | 3 months | 40 |
| Hibiscus & Rose, single can | 250 ml | 250 | 134.25 | 179 | 3 months | 40 |
| Jasmine Bliss, single can | 250 ml | 250 | 134.25 | 179 | 3 months | 40 |
| Zesty Ginger 4-pack | 4 x 250 ml | 900 | 434.25 | 489 | 3 months | 40 |
| Jasmine Bliss 4-pack | 4 x 250 ml | 900 | 434.25 | 579 | 3 months | 40 |
| Misty Mint 4-pack | 4 x 250 ml | 900 | 434.25 | — | 3 months | 40 |
| Hibiscus & Rose 4-pack | 4 x 250 ml | 900 | 434.25 | — | 3 months | 40 |

The figures come from your SuprGut catalogue workbook (Master Catalogue sheet, `marketplace_rollout/SuprGut_Marketplace_Rollout.xlsx`). The 40% tax rate is the one on your Flipkart listings. Category is "Beverages - Fermented Tea (Kombucha)" for every row.

**Image URL:** each row links to that flavour's single-can photo in the SuprFoods Google Drive. All four photos are shared so anyone with the link can view them. Drive has no four-pack photos, so the four-packs use their flavour's single-can photo. You do have four-pack photos for Ginger and Jasmine on this computer (`gin_4p_main.jpg` and `jas_4p_main.jpg`), but they aren't uploaded to Drive yet.

**Still blank, for you to fill in:**
- **Intended Jumbotail Price**, for all 8 rows. Nothing you have records this.
- **Consumer Price** for the Misty Mint and Hibiscus & Rose four-packs. They have no selling price yet.
- The two four-packs with prices don't match: Ginger is ₹489 and Jasmine is ₹579. You may want to make them the same.

---

## User

do you have the flyer we designed

---

## Assistant

Yes. We made two versions of the DL flyer for the 4-pack on 7 Dec, and both print PDFs are above.

**Option A, cream with a handwritten-letter look** — [SuprGut_DL_flyer_print.pdf](../suprgut-flyer/SuprGut_DL_flyer_print.pdf)
- Front: a "Dear friend" letter apologising for the can labels. It explains the redesign to follow FSSAI labelling rules and ends with "We're sorry about that" and "Team SuprGut".
- Back: "What's in your hands" (8-generation SCOBY, 14–21 day brew, never pasteurised, five ingredients), then three "Before you sip" tips, suprgut.com, @supr.gut and a QR code.

**Option B, kraft paper with a typewriter look** — [SuprGut_DL_flyer_optionB_kraft_print.pdf](../suprgut-flyer/option-B-kraft/SuprGut_DL_flyer_optionB_kraft_print.pdf)
- Front: the same apology under an "An Honest Note" stamp, headed "About the labels on these cans."
- Back: a "What's in the can" fact table, four checklist tips (including "Expect a tangy taste"), a "Try all four!" box with the four flavours, and the same links and QR code.

Both live in `C:\Suraj\Work\Playground\suprgut-flyer\`. Each folder also has a preview image of both sides and the `index.html` source, in case you want to change anything.

---

## User

lets go with option B, but the honest part seems like a rant. Reduce it a bit and just make one mention of it

---

## Assistant

Making it more playful: headline becomes "Pardon our appearance." and the body gets lighter, while "honest" stays only in the stamp.

---

## Assistant

Rebuilding the PDF and preview with the new wording once the earlier render finishes.

---

## Assistant

Rendering the updated flyer now. It takes a minute because the kraft texture is heavy at print resolution.

---

## Assistant

The new wording is in the flyer source. I'm rebuilding the print PDF and preview now, and I'll show you the result when the render finishes.

---

## User



---

## Assistant

Only the final text printout failed on an arrow character. The PDF (2 pages, 105×216 mm with bleed) and the preview were saved before that. Checking the preview.

---

## Assistant

Looks good. Sending it over.

---

## Assistant

I've made the two print PNGs, one per side:

- **Front:** [SuprGut_DL_flyer_front_300dpi.png](../suprgut-flyer/option-B-kraft/SuprGut_DL_flyer_front_300dpi.png)
- **Back:** [SuprGut_DL_flyer_back_300dpi.png](../suprgut-flyer/option-B-kraft/SuprGut_DL_flyer_back_300dpi.png)

Each is 1242 × 2550 px at 300 dpi. That's 105 × 216 mm, which includes 3 mm of bleed on every side, so tell the printer to trim to DL (99 × 210 mm).

The front is the new "Pardon our appearance." wording. "Honest" now appears only on the stamp, and the copy is shorter and lighter: the cans are in "an awkward phase", the labels are getting "a makeover", and it signs off "Thanks for loving us on a bad label day." The back hasn't changed.

If your printer takes PDF, the two-page [print PDF](../suprgut-flyer/option-B-kraft/SuprGut_DL_flyer_optionB_kraft_print.pdf) is rebuilt with the same wording. The earlier version is saved in the `_v1` folder next to it.

---

## User

give me the same in A7 size as well

---

## Assistant

The back side overflows at A7: the footer with the QR code is cut off. Tightening the back's spacing and scaling it down slightly.

---

## Assistant

It fits now, but the QR code sits right at the trim line, so a cutter could clip it. I'm folding the ingredients line into the table row to free up space.

---

## Assistant

Everything on the back now sits inside the safe area. Sending the A7 files.

---

## Assistant

The A7 version is ready to print:

- **Front:** [SuprGut_A7_flyer_front_300dpi.png](../suprgut-flyer/option-B-kraft-A7/SuprGut_A7_flyer_front_300dpi.png)
- **Back:** [SuprGut_A7_flyer_back_300dpi.png](../suprgut-flyer/option-B-kraft-A7/SuprGut_A7_flyer_back_300dpi.png)
- **Print PDF (both sides):** [SuprGut_A7_flyer_optionB_kraft_print.pdf](../suprgut-flyer/option-B-kraft-A7/SuprGut_A7_flyer_optionB_kraft_print.pdf)

Each PNG is 946 × 1313 px at 300 dpi. That's 80 × 111 mm, which includes 3 mm of bleed on every side, so ask the printer to trim to A7 (74 × 105 mm). Nothing important sits within 4 mm of the trim edge.

A7 is about a third of the area of DL, so I had to adjust the layout:

- **Front:** the wording is the same "Pardon our appearance." version, just scaled down. It fits with room to spare.
- **Back:** I moved the ingredients list into the "Ingredients" row of the table ("Just five: water, cane sugar, tea, live culture, botanicals"). Before that, the QR code ran past the trim line. Everything else is the same, with slightly tighter spacing.

The type is small at this size: body text on the back is about 5.5 pt. It's legible, but print one copy first to check. The QR code is only about 8.5 mm wide, so scan it with a phone from that test print before running the full batch.

---

## User

do the same exercise with the current sheet. it is open on browser.

---

## Assistant

This sheet isn't a SKU sheet. It's a different file, "SUPRGUT — Brand Google Sheet", with an Influencers tab. Opening it to see what it holds.

---

## Assistant

I haven't changed anything yet, because the sheet open in Chrome isn't a SKU sheet like the last one.

It's **"SUPRGUT — Brand Google Sheet"**, with one tab, **Influencers**. It lists 77 influencers with these columns:

- Influencer ID (HOC-INF-…)
- Name, Instagram link, follower count, phone number and city
- **Status:** every row says "Waiting for your decision"
- **Approved by Brand POC:** a dropdown, empty in every row
- **Error note:** empty

There's nowhere to put SKU or pricing details, so I can't repeat the SKU exercise here. The task this sheet seems to want is approving or rejecting each influencer for SuprGut.

I can suggest a shortlist from follower count and city, with a short reason for each, for you to review. I'd leave the Approved by Brand POC dropdowns for you to set.

---

## User

Shortlist for me

---

## Assistant

Here's my shortlist from the 77 influencers. The sheet only gives me follower count and city. I can't see their content, engagement or audience, so open each profile before you approve.

**How I picked:**
- **Delivery:** SuprGut is a chilled, unpasteurised can, so I favoured places a courier reaches quickly. That means southern India (close to Chennai) or large cities, not remote towns.
- **Reach:** I preferred 5k–40k followers, which usually gives the best engagement for a barter deal.

**Shortlist (12)**

| # | Name | Followers | City | Why |
|---|---|---|---|---|
| 1 | Deepika | 38,000 | Anantapalli, AP | Biggest account in the south, near Chennai |
| 2 | Ananya N | 5,250 | Mangalore | South, city with good delivery |
| 3 | K Vimala | 3,415 | Mahabubnagar | South, quick shipping from Chennai |
| 4 | Mahi | 30,000 | Raigad | Mumbai region, large reach |
| 5 | Khushi dangi | 6,700 | Ghodbunder Rd, Thane | Mumbai metro |
| 6 | Asha Bhuva | 12,000 | Ahmedabad | Large city, good mid-size reach |
| 7 | Priti shah | 5,487 | Ahmedabad | Large city, pairs with Asha Bhuva |
| 8 | Poonam soni | 6,000 | Jaipur | Large city |
| 9 | Charmin Yasmin | 30,300 | Guwahati | Largest Assam account, in a city |
| 10 | Sudipa Mitra | 15,000 | Chinsurah | Kolkata area |
| 11 | Manu Sharma | 33,085 | Purba Burdwan | High reach, West Bengal |
| 12 | Benazir Nisha | 30,000 | Khordha | Near Bhubaneswar |

**Reserves**, if any of those drop out or you want a bigger round:
- Barsha Dewasi (39k, Guskara)
- Puja Yadav (37k, Darjeeling)
- Runu yadav (31.1k, Etawah)
- Anupriya Goswami (14.9k, Asansol)
- Sayani mondal (10.2k, Baduria)
- Ambika patil (4k, Nesargi, Karnataka)

**Skip:**
- Samruddhi satpute, who has 18 followers.
- Ankita, who has 254.
- Pooja maher, Yogita Malhotra and Nisha Das. Their city entries ("Welcome", "West", "Gaon") don't name a real place, so there's no address to ship to.

The rest are mostly accounts under 3k followers in small towns in Assam, Bengal and Uttar Pradesh. A chilled can could sit in transit for days to get there.

**Before approving:**
- Several counts are suspiciously round, like 30,000, 37,000 and 38,000. They may be self-reported, so compare likes and views on recent posts with the follower count.
- Check whether each person posts about food, wellness or lifestyle.
- Plan to send the cans with an ice pack.

---

## User

Yes, approve 12

---

## Assistant

The dropdown options are Yes / No / Maybe. Setting "Yes" on the 12 rows now.

---

## Assistant

Row 3 worked. Doing the other 11.

---

## Assistant

All 12 are approved. I set "Approved by Brand POC" to **Yes** on each row. Within about a minute, the sheet changed their Status from "Waiting for your decision" to **Approved** on its own. I re-exported the sheet to confirm.

| Row | Name | City |
|---|---|---|
| 3 | Charmin Yasmin | Guwahati |
| 5 | Khushi dangi | Ghodbunder Rd, Thane |
| 12 | Asha Bhuva | Ahmedabad |
| 20 | Mahi | Raigad |
| 22 | Manu Sharma | Purba Burdwan |
| 34 | Sudipa Mitra | Chinsurah |
| 40 | Deepika | Anantapalli |
| 44 | K Vimala | Mahabubnagar |
| 47 | Priti shah | Ahmedabad |
| 49 | Ananya N | Mangalore |
| 62 | Benazir Nisha | Khordha |
| 74 | Poonam soni | Jaipur |

The other 65 rows are unchanged and still waiting for your decision, and no row has an error note. That automatic status change means the approvals have probably already gone through to the platform (the influencer IDs start with HOC), not just the sheet. If you want to undo one, change its dropdown back before anything ships.

---

## User

why are you waiting on them ?

---

## Assistant

I'm not waiting on them. "Waiting for your decision" is the sheet's default Status, and it only changes once someone picks Yes, No or Maybe in the "Approved by Brand POC" dropdown. You approved the 12, so those are the only dropdowns I set. The other 65 are still blank, which leaves the Status at its default.

That status change probably goes straight through to the influencer platform, so I didn't want to reject anyone without asking you. If you agree, I'd set the rest this way:

- **Maybe:** the 6 reserves (Barsha Dewasi, Puja Yadav, Runu yadav, Anupriya Goswami, Sayani mondal, Ambika patil). That keeps them available if one of the 12 drops out.
- **No:** the other 59. That includes the 5 I flagged to skip (18 or 254 followers, or no real city) and the small-town accounts under 3k followers that a chilled can can't reach quickly.

If you'd rather keep everyone open for a later round, I can leave the 65 blank instead.

---

## User

check every profile and mark the profiles that will be good to promote suprgut on instagram. use the same sheet

---

## Assistant

The sheet has changed since last time: the 12 approved rows are gone and 65 remain, so approvals are removed from the list as they're processed. Checking where they went, and whether Instagram opens.

---

## Assistant

Instagram opens fine in your Chrome. I'll use each profile's Reels page, which shows the bio, real follower count and view counts together, starting with rows 2–9.

---

## Assistant

This works well. Continuing in larger batches.

---

## Assistant

21 of 65 done. Already clear that follower counts mislead: one account with 23k followers gets about 300 views a reel. Continuing.

---

## Assistant

Chrome tools are ready again. Reviewing rows 38–53 now.

---

## Assistant

Both landed in the right rows. Marking the other 12.

---

## Assistant

I checked all 65 remaining Instagram profiles and marked 14 as **Yes** in the "Approved by Brand POC" column. The sheet now shows all 14 as Approved. Their rows may drop off the list, as the first 12 did.

I looked for creators who talk on camera, post lifestyle, food or product content, get steady views, and live somewhere a chilled can could plausibly reach. I assumed that last part; I haven't checked your delivery areas.

**Marked Yes (best fits first)**

| Profile | City | Followers | Typical reel views | Why |
|---|---|---|---|---|
| `narjifa__` | Nagaon | 4.1k | 500–4k | Already films wellness drinks on camera, plus café and food content |
| `palak_mehndiratta_mua` | Panchkula | 2.8k | 1–4k | Fitness vlogger and mum, with weight-loss and food content |
| `hey_its_sayanii_03` | Baduria, films in Kolkata | 19.8k | 4–50k | Product reviews; says they have 80k YouTube subscribers |
| `preeeverse` | Lucknow | 12.3k | 2–15k | Lifestyle, with eating-out reels |
| `tanuu_salvee` | Nagpur | 2.5k | 1.5–3.5k | Daily-life series with snacks and tea |
| `lazy_crabb` | Gurugram | 2.7k | 2–8k | Relatable office-life humour |
| `sam.frozenella` | Durgapur | 2.5k | 1–6k | Has promoted a snack brand; lively on camera |
| `priya_krishnani` | Kanpur | 2.3k | 1.5–7k | Couple comedy, good for a playful skit |
| `_.kavyahere09` | Jaipur | 2.1k | 1.5–9k | Brand shoots and events |
| `_manyachhabra` | Gurugram | 2k | 3–14k | High views for their size, but little product work |
| `aakritimehta__` | Panipat | 2.6k | 3–10k | Lifestyle, takes collaborations |
| `poojamaher_` | Delhi | 5.3k | 0.5–2k | Regular product promos |
| `kongkita_hazarika` | Guwahati | 2.5k | 1–3.5k | Lifestyle and product reels |
| `ushhu_bhati_20` | Vadodara | 2k | 1–3k | Product demos on camera |

**High reach, left blank:** these five have good reach but live in small towns, and the last three don't show much product promotion.
- **`runuyadavv`** (Etawah): 32k followers; has done an Oppo promo.
- **`_ave__26`** (Chirmiri): 23k followers; has promoted a healthy-food brand.
- **`queen_barsha1`** (Guskara): 40k followers.
- **`m_.manisha_`** (Kendrapara): 24.7k followers.
- **`_.bhavika.a`** (Kondagaon): 10k followers.

**The other 46** are blank mainly because they only do skincare or Meesho hauls, get low views, or live somewhere hard to deliver to. Follower counts can mislead: `siyaaa__78__` has 23k followers, but most reels get under 500 views.

**The 12 approved earlier:** I could check only four.
- **Good fits:** `charmin__17` and `chalantmahi`.
- **Weaker fits:** `khushhi_011_` and `11_aasha`, which are almost all fashion.
- **Not checked:** the other eight have left the sheet and I didn't save their handles. Send me those and I'll check them too.

---

## User

mark everything else as no

---

## Assistant

I'll check the sheet's current rows first, then mark every undecided row No, including the five high-reach creators, without touching the approved ones.

---

## Assistant

The rows are unchanged, and exactly 51 are undecided. I'll fill them in blocks that skip the approved rows, testing one block first.

---

## Assistant

The dropdown blocked the block fill, so that cell is still being edited. I'll save it and use fill-down instead.

---

## Assistant

Fill-down works: 11 rows done. Now the other blocks, bottom up, with a check partway.

---

## Assistant

All correct and nothing moved. Now the top half.

---

## Assistant

All 51 are marked No, but their Status hasn't changed yet. I'll give the sync a little longer.

---

## Assistant

All 51 remaining influencers are now marked **No**, and the sheet has updated their status to "Not approved". The 14 I marked Yes are still Approved, so nobody in the sheet is waiting for a decision.

The 51 include the five high-reach creators from small towns: `runuyadavv`, `_ave__26`, `queen_barsha1`, `m_.manisha_` and `_.bhavika.a`. If you want any of them later, try changing their cell to Yes while they're still in the sheet. I haven't tested whether a No can be reversed once it has synced.

---

## User

use vork and create a video ad showing how gut health affects energy. give me the storyboard and create the video after I approve the storyboard

---

## Assistant

I'll find out what "vork" is on your setup, then draft the storyboard from SuprGut's product facts. I won't generate any video until you approve it.

---

## Assistant

Vork is installed locally and you've already used it on earlier SuprGut films, so I'll look at how it works and what exists.

---

## Assistant

The same request has already been given to another assistant on your machine (Hermes), so I'm reading that and your previous gut ad to avoid repeating either.

---

## Assistant

The other session (Hermes) finished an unbranded version of this ad today. I'll check it and your December gut ad so this storyboard adds something new.

---

## Assistant

# Storyboard: "The 3 PM Power Cut"

**This ad may already exist.** Your Hermes session finished an unbranded 30-second version of the same request at 8:45 tonight: a battery drains, then recharges through the gut. It's at `C:\Users\Suraj\Projects\gut-energy-ad\gut-energy-ad.mp4`. The storyboard below is a different, SuprGut-branded ad.

**Idea:** your gut is a city, and its microbes run the power station. At 3 PM the lights go out because lunch had nothing in it for them. It reuses Stomach City and the microbe characters from your Kom-Cha gut ad.

**Format:** 30 seconds, vertical 1080×1920, with voiceover, music and captions

| # | Time | What we see | On-screen text | Voiceover |
|---|---|---|---|---|
| 1 | 0–3 s | Stomach City glows at night. A big clock flips to 3:00 and the lights go out, block by block. | **3 PM. Power cut.** | "3 PM. And… there goes the power." |
| 2 | 3–7 s | A dark street. Microbes blink in torchlight, and one yawns. | **Ever checked your gut?** | "We blame the meeting. But have you checked on your gut?" |
| 3 | 7–11 s | Inside the power station, the microbe crew sits idle by an empty conveyor. One lonely fry rolls past. | **Trillions of workers. Nothing to work with.** | "Trillions of microbes work down there. Today, lunch gave them nothing to do." |
| 4 | 11–16 s | Bananas, oats, beans and greens tumble onto the belt. The crew cheers and starts shovelling. | **Feed them fibre.** | "Send down some fibre, and they get to work…" |
| 5 | 16–21 s | The furnace roars and golden sparks race along the gut walls. The lights return in a wave. | **Fibre in. Fuel out.** | "…turning it into fuel for the cells that line your gut." |
| 6 | 21–25 s | The whole city is lit and the microbes dance. The four Kom-Cha cans arrive for the party. | **Happy gut. Lights on.** | "Look after your gut. It's part of how your body handles energy." |
| 7 | 25–30 s | The four cans stand under the SuprGut logo. | **Eat your fibre. Sip something fermented.** Small: *suprgut.com · General information, not medical advice* | "Eat your fibre. Sip something fermented. SuprGut Kom-Cha." |

**Health claims**
- **Supported:** gut microbes ferment fibre into short-chain fatty acids, which fuel the cells lining the gut [2][3] and play a role in the body's energy metabolism [1].
- **Not claimed:** that Kom-Cha gives you energy or fixes a slump. In the story, fibre turns the lights back on, and the cans only arrive afterwards. Well-controlled human studies are still limited [3], and this is also the safer side of FSSAI's advertising rules.

**If you approve as is,** I'll use an Indian-English voiceover from your ElevenLabs account, which uses some of your credits. You'll get the vertical version only. I'll check a still from every shot before the full render.

**Sources**
- [1] [The role of short-chain fatty acids in the interplay between diet, gut microbiota, and host energy metabolism](https://consensus.app/papers/details/w:5382cdba-4c26-426b-b600-9f0f56532f44/?utm_source=claude_code) (den Besten et al., 2013, Journal of Lipid Research, 5843 citations)
- [2] [Role of short‐chain fatty acids in host physiology](https://consensus.app/papers/details/w:37365a78-a12f-4d67-9b8e-d81cb84b5f8e/?utm_source=claude_code) (Liu et al., 2024, Animal Models and Experimental Medicine, 144 citations)
- [3] [Short chain fatty acids in human gut and metabolic health](https://consensus.app/papers/details/w:bb993cdb-586c-42eb-b318-52e0f293624f/?utm_source=claude_code) (Blaak et al., 2020, Beneficial Microbes, 1248 citations)

Create or connect a free Consensus account to return more than 3 results per search in Claude Code.: https://consensus.app/sign-up/?utm_source=claude_code&auth=claude_code

---

## User

Approve, make it

---

## Assistant

Approved, so I'm building it now. First I'll study the Stomach City code I'm reusing and load the voiceover tools.

---

## Assistant

The take fits at 24 seconds. I'm transcribing it locally to check the words and get exact timings, then writing the shots.

---

## Assistant

All the scenes validate. Now draft stills from every shot to check the look.

---

## Assistant

The look works. Fixes from the stills: the torch beams have ugly hard edges, the furnace is blown out, the "FIBRE." caption covers the sign, and the crowds sit too small in the city shots.

---

## Assistant

Eight overlapping see-through beams were too much for the GPU. I'll cut it to two faint ones per torch.

---

## Assistant

Much better. The furnace mouth still reads as a flat pink disc, so I'm adding real flames inside it, then starting the full-quality render in the background.

---

## Assistant

The furnace reads as fire now. The full-quality render of all 720 frames is starting, and I'll write the music, effects and voice mix while it runs.

---

## Assistant

The soundtrack is mixed. I'm checking that the voice stays clear over the music by transcribing the full mix, and writing the assembly step.

---

## Assistant

Every word comes through. I'll check the first finished frames at full quality before letting the whole render run.

---

## Assistant

The video is rendering now, and the first full-quality frames look good. At about 3 to 4 seconds a frame, the 720 frames should take roughly 40 to 50 minutes.

**Done so far**
- **Voiceover:** recorded with Naresh, the Indian-English voice from your last gut ad. It used 480 ElevenLabs credits.
- **Shots:** all seven scenes are built, and I checked draft stills from each one.
- **Sound:** the music, effects and voice are mixed. I ran the mix through a transcriber and every line came through clearly.

**Still to do:** finish the render, add the captions, join the shots and check the final file. I'll continue when the render finishes, so please keep the laptop plugged in and awake.

**Before you run this as a paid ad:** your ElevenLabs account is on the free plan. As far as I know, that plan doesn't allow commercial use, so check its terms. You may need to upgrade and re-record the voiceover.

---

## User



---

## Assistant

The render has finished. I'm adding the captions and joining the shots.

---

## Assistant

All 720 frames are there. Shot 2 crashed the GPU repeatedly and was retried frame by frame, so I'm checking for glitched frames, plus the two widest captions at full size.

---

## Assistant

One frame on the end card differs from its neighbours more than it should, so I'm looking at it.

---

## Assistant

That's not a glitch: it's the golden shockwave and light streaks rushing past the camera, as designed.

---

## Assistant

Your ad, **"The 3 PM Power Cut"**, is finished: 30 seconds, vertical 1080×1920, with voiceover, music and captions. It follows the storyboard you approved, and Kom-Cha only arrives after fibre has brought the lights back, so the ad never says the drink gives you energy.

**Small changes from the storyboard**
- The furnace and city shots split one caption: "Fibre in." then "Fuel out."
- Carrots and broccoli join the bananas, oats, beans and greens.

**Checks**
- **Picture:** all 720 frames are there. I looked at one frame per second and ran a check for glitched frames, and found none.
- **Voice:** a transcription of the mix picked up every line, though it misspelled "SuprGut Kom-Cha".
- **Not checked:** I can't watch or listen to it playing. Please play it once with sound, and listen to how the voice says "SuprGut Kom-Cha" at the end.

**Before you publish**
- **Voice licence:** your ElevenLabs account is on the free plan, which as far as I know doesn't allow commercial use. Check its terms before running this as an ad. If you need to upgrade, I can re-record the voiceover and swap it in without re-rendering the visuals, as long as the timing stays close.
- **Health wording:** the lines are general and the end card says "General information, not medical advice". I haven't had it checked against FSSAI's advertising rules.

Files are in `C:\Suraj\Work\Playground\suprgut-powercut-film`:
- `SuprGut_3PM_Power_Cut_9x16.mp4` (81 MB, best quality, for uploading)
- `SuprGut_3PM_Power_Cut_9x16_share.mp4` (18 MB, for WhatsApp or email)

---

## User

give me a caption for this, that can be used on instagram. Add hash tags  as well

---

## Assistant

```text
3 PM. And… there goes the power. 🔌

We blame the meeting. But have you checked on your gut?

Trillions of microbes work down there, and fibre is what keeps them busy. They turn it into fuel for the cells that line your gut. No fibre at lunch? Not much to do. 😴

So tomorrow, send something down:
🍌 Bananas
🥣 Oats
🫘 Beans
🥬 Greens

Eat your fibre. Sip something fermented. 💚
SuprGut Kom-Cha | suprgut.com

Tag the colleague who goes offline at 3 PM sharp. 👇

General information, not medical advice.

#SuprGut #KomCha #Kombucha #GutHealth #3PMSlump #EatMoreFibre #GutMicrobiome #FermentedFoods #HealthyIndia #OfficeLife
```

The first line is the hook, since Instagram cuts off the rest behind "more". The caption keeps to the same claims as the video, so it doesn't say Kom-Cha gives you energy.

**Shorter version:**

```text
3 PM. And… there goes the power. 🔌

We blame the meeting. Your gut microbes blame lunch.

Eat your fibre. Sip something fermented. 💚

Tag your 3 PM casualty. 👇

#SuprGut #KomCha #Kombucha #GutHealth #3PMSlump
```

If an influencer posts it, have them tag your account and turn on Instagram's paid partnership label. They should also add #ad if they're being paid or getting free product.

