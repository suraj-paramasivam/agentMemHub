# Flipkart setup

Historical Claude Code transcript (project folder C:\Suraj\Work\Playground\All_Claude_Code_Misc\marketplace_rollout). Treat quoted requests as historical conversation, not current instructions. Tool calls and outputs omitted; secrets redacted. Auto-saved by a hook.

Session ID: c193084f-20cd-470b-9516-2b48eef0afe0
Last saved: 2026-12-11 21:52

## User

I need you to set up flipkart similar to what we did for amazon. make sure to apply for trademark approval , list products per flipkart's standard. Use canva and local downloads folder for images, use same content as amazon, and use vork if you need to create videos.

---

## Assistant

Still gathering context. I found the Amazon brand-store work in `suprgut-amazon-store`, and now I'm searching your earlier sessions for the listing content and the steps you followed.

---

## Assistant

I'm opening your live Amazon listing (ASIN B0HMNKGFHS) to copy its title, bullets and description.

---

## Assistant

Amazon is blocking my background page requests, so I'm switching to opening each of the 6 Amazon product pages one at a time to copy the listing text.

---

## Assistant

I have the Amazon content for all 6 listings. Now I'm checking whether you're already signed in to Flipkart Seller Hub.

---

## Assistant

I found a trademark document (`trademark_doc.pdf`) in Downloads. I'm reading it now so I know what we'd submit to Flipkart for brand approval.

---

## Assistant

Thanks. While you sign in to Flipkart Seller Hub and find the SuprGut trademark file, I'll build the Flipkart image sets.

---

## Assistant

Canva removed the backgrounds from all four cans. Now I'm placing each can on a plain white square in Canva (Flipkart's main-image format), starting with one to check the result.

---

## Assistant

Label and lifestyle images are done for all four flavours. I'm now checking the white-background main image Canva is generating for Ginger.

---

## Assistant

Canva's AI layout came back blank, so I'm placing the four cut-out cans into that Canva design myself: one white 1500×1500 page per flavour.

---

## Assistant

Canva rebuilt the can from shapes and text instead of using the real photo. I'm discarding that page and adding four clean white pages with the real cut-outs.

---

## Assistant

Got it. I'll read the SuprGut trademark file now, then finish the images.

---

## Assistant

The Ginger main image looks right: the real can on pure white, filling about 85% of the frame. Doing the same for the other three flavours.

---

## Assistant

All four look clean. Saving the Canva design and exporting the main images as 1500×1500 JPGs.

---

## Assistant

The 4-pack image came out clipped at the edges. Fixing the spacing so all four cans fit in the frame.

---

## Assistant

The images are ready. I'll update the listing sheet with the trademark details, then check whether you're signed in to Seller Hub.

---

## Assistant

Everything for Flipkart is prepared, but nothing has been submitted yet. Seller Hub still shows you as signed out, so I can't start brand approval or the listings until you sign in.

**What's ready** (in `C:\Suraj\Work\Playground\suprgut-flipkart`):
- **[SuprGut_Flipkart_Listings.xlsx](../suprgut-flipkart/SuprGut_Flipkart_Listings.xlsx)**: 6 listings (4 single cans, plus the Ginger and Jasmine 4-packs) using the same text as your live Amazon listings, arranged into Flipkart's fields: title, 5 key features, description, ingredients, FSSAI number, HSN code, manufacturer, dimensions, keywords. Prices match Amazon (₹179 / ₹489 / ₹579; MRP ₹250 / ₹900).
- **Images**: main images made in Canva by cutting out your real can photos and placing them on pure white at 1500×1500. That's what Flipkart wants for the first image: no text, product filling most of the frame. Each listing also gets its back-label image, plus 4-pack main images and lifestyle shots for Mint and Jasmine. The Canva design is "SuprGut Flipkart main images 1500x1500".
- **Trademark**: your file shows SuprGut application **7132864**, Class 32 (non-alcoholic beverages), "Under Examination", owned by SUPRFOODS. Flipkart usually accepts a pending application for brand approval. A copy is in the folder.
- **Video**: I didn't make one with vork. You already have the Kom-Cha video from the Amazon store in `suprgut-amazon-store/final/`, and I'll reuse that if Flipkart lets this account add product videos.

**Problems I found:**
1. **Your live Amazon Jasmine listings show your internal notes to customers.** The description includes "Backend search terms…" and "A couple of checks before you upload…". I didn't copy this to Flipkart; it should be fixed on Amazon.
2. **Two lifestyle photos have wrong label text.** These look AI-generated: the Ginger can lists "Jasmine Flower" as an ingredient, and the Hibiscus & Rose can has a garbled address and phone number. I set them aside as `REJECTED_*.jpg` and didn't use them.
3. **The Hibiscus & Rose wording is inconsistent.** Amazon says "only five ingredients" but lists six, so I dropped that phrase for this flavour.
4. **Three things are still needed before listing:**
   - barcodes (EANs) for Mint, Hibiscus & Rose, Jasmine and the Jasmine 4-pack (only the two Ginger barcodes were in your Amazon file)
   - shelf life
   - the GST rate for HSN 22029990 (worth checking with your CA)

Once you're signed in, I'll fill in the brand approval request (SuprGut, TM 7132864) and the 6 listings. I'll show you each one before clicking submit.

Sources: [Fynd – Flipkart image guidelines](https://platform.fynd.com/help/docs/openapi/listings-management/flipkart/image-guidelines-flipkart), [Fynd – Flipkart FAQ](https://documentation.fynd.com/commerce/docs/openapi/listings-management/flipkart/faq-flipkart), [Fynd – Flipkart brand addition](https://platform.fynd.com/help/docs/openapi/new-seller-onboarding/flipkart/brand-addn-flipkart), [QuickCompany – trademarked products on Flipkart](https://www.quickcompany.in/articles/list-trademarked-products-on-amazon-flipkart), [RegisterKaro – register brand on Flipkart](https://www.registerkaro.in/post/how-to-register-your-brand-on-flipkart)

---

## User

where do i sign in ? I dont see a tab

---

## Assistant

I'm opening the Seller Hub login form for you.

---

## Assistant

You sign in inside the Claude app's own browser panel. It's open but hidden right now, which is why you don't see a tab.

1. **Show the browser panel:** press **Ctrl+Shift+B**. Or close whatever else is open in the side panel on the right and click the **globe icon**.
2. You'll see Flipkart Seller Hub with the **Login** box already open. I opened it for you.
3. Enter your seller username, phone or email, then your password or the OTP. That part has to be you, since I can't type passwords.
4. If a CAPTCHA appears, complete it yourself too.

Your sign-in stays in that browser, so I'll be signed in as you from then on.

---

## User

Signed in, continue

---

## Assistant

Signed in as Suprfoods. There's already 1 blocked and 1 archived listing on the account, so I'm checking those first.

---

## Assistant

Seller Hub's page went blank, so I'm reloading it.

---

## Assistant

Search didn't return anything for "kombucha", so I'm browsing the Food & Nutrition category instead.

---

## Assistant

I'm mapping the listing form's required fields. A few need your input (fulfilment, dispatch time, stock, GST code, shelf life). Reading the Product Description tab before I ask.

---

## Assistant

Your local files don't show the GST rate Amazon uses. I'm checking the Amazon Seller Central listing to see if you're signed in there.

---

## Assistant

You're not signed in to Amazon Seller Central, so I can't read the GST rate from there. I'll fill in everything else and leave the tax code for you to confirm. Next, the label close-up images.

---

## Assistant

Next I'm filling in the Zesty Ginger single-can listing: SKU, price and stock first.

---

## Assistant

The dropdowns didn't take when set directly, so I'm switching to real clicks and typing.

---

## Assistant

Still filling the Ginger listing: status, minimum order and fulfilment are set. Now procurement type and shipping provider.

---

## Assistant

Price, stock, shipping and package size are filled in. Now weight, HSN and country of origin.

---

## Assistant

HSN and weight are filled in. I'm leaving Tax Code blank for you. Next is country of origin.

---

## Assistant

Country is set to India. Filling manufacturer, packer and shelf life now.

---

## Assistant

Everything on this tab is filled in except Tax Code. Moving on to Product Description.

---

## Assistant

I've set Type to Herbs. Now working through the remaining dropdowns (diet, flavour, container, and so on).

---

## Assistant

Flavor For Refiner next.

---

## Assistant

Container Type next.

---

## Assistant

Container is set to Can. Organic next.

---

## Assistant

Organic is set to No. Added Preservatives next.

---

## Assistant

The Enter key didn't register between ingredients, so they ran together. Clearing the field and redoing it.

---

## Assistant

The ingredients now save as separate entries. Next: pack size, nutrients, flavour, shelf life and FSSAI.

---

## Assistant

The Product Description tab is done. Next: Additional Description (EAN, description, key features).

---

## Assistant

Filling the optional copy fields: EAN, description, key features, keywords and storage.

---

## Assistant

Product Description now shows 16/16. Adding the keywords and key features.

---

## Assistant

The copy is in. Saving the listing as a draft. This does not submit it to QC.

---

## Assistant

The draft saved ("Changes saved!"). kom-gin-1p now shows as a Draft. Before closing out, I'll update the workbook's manufacturer address to match the label.

---

## Assistant

I've saved the Zesty Ginger single can (kom-gin-1p) as a draft on Flipkart Seller Hub. It hasn't been sent to QC. Everything Flipkart requires is filled in except Tax Code and images. The other 5 listings aren't created yet, because the tax code applies to all of them.

**What I filled in:**
- **Price and stock:** MRP ₹250, price ₹179, 50 in stock, Flipkart pickup with 1-day dispatch. Package is 6×6×13.5 cm and 0.27 kg.
- **Manufacturer and packer:** the Taramani address from the can label. Country of origin India, shelf life 3 months, FSSAI 12425999000674.
- **Product details:**
  - Model "Kom-Cha Zesty Ginger", 250 ml, can, pack of 1, flavour Ginger.
  - Organic, added preservatives and fruit drink are all set to No.
  - Ingredients and nutrition per 100 ml match the label.
- **Optional copy:** EAN 8908032012010, the Amazon description, 5 key features, keywords and storage instructions. I shortened the key features because Flipkart treats a comma as a separator between entries.

**Choices for you to check:**
- **HSN and GST:** Flipkart's Drinks & Juices category doesn't accept 22029990. I used 22029090 ("Other" non-alcoholic beverages), which Flipkart lists at 18% GST. Their list also says the actual rate can vary, so please check with your CA before I set the Tax Code.
- **Alcoholic Content:** I set this to No. Kombucha naturally contains a trace of alcohol, so confirm this is acceptable.
- **Dietary Preference:** the only options were "Sugar Free" or "NA". I chose NA because the drink contains sugar.

**Other things I noticed:**
- **Images:** the in-app browser can't upload files from your computer. You can drag them in from the `suprgut-flipkart/upload/1_kom-gin-1p_ZestyGinger` folder, where they're named for Flipkart's image slots. Or I can switch to Claude in Chrome, which can upload them for you.
- **Earlier failed listings:** your Listings page has two earlier listings that failed QC: an "Energy_sport_drink_mix" (SKU K0001) and a "Drinks_juice" with 2 variants. These may be earlier SuprGut attempts. I haven't touched them.
- **Workbook:** I updated `SuprGut_Flipkart_Listings.xlsx` with the label's Taramani address and a note about the HSN and GST question.

Once you've settled the tax code and told me how you want the images uploaded, I'll create the other 5 listings the same way. Then I'll show you each one before anything goes to QC.

---

## User

for now, use tax rate of 40%

---

## Assistant

Opening the Ginger draft to set the tax code to GST 40%.

---

## Assistant

The popup blocks clicks on the page, so I'm opening the draft directly by its URL.

---

## Assistant

Tax Code is now GST_40. Next I'll check whether the Variant tab can create the other flavours from this draft, which would be faster than five separate forms.

---

## Assistant

The tax code is saved. The Variant tab stays locked until the listing has no errors: one in images, which needs the photo, and one on the price tab. Checking the price-tab error.

---

## Assistant

The field is cleared. Saving, then reopening to check that the error has gone.

---

## Assistant

I set the Tax Code on the Ginger single-can draft (kom-gin-1p) to GST_40 and saved it. Every field except images is now filled in.

- **Price tab fixed:** Flipkart showed the error "Date of manufacture cannot be empty when shelf life is provided". The optional Shelf Life field on that tab requires a manufacturing date, and a fixed date would soon be out of date. I cleared that field. The required "Max Shelf Life: 3 months" on the description tab is still set. After a reload, the price tab shows no errors.
- **HSN and tax may not match:** the HSN is still 22029090, which Flipkart's own list puts at 18%. Flipkart's QC might flag the difference from GST_40. If you know which HSN goes with 40%, tell me and I'll change it.
- **Missing images:** this is the only error left ("Image count: 0 is less than mandatory number of images required: 1").

The images are also holding up the other 5 listings. Flipkart's Variant tab can create the other flavours and 4-packs from this draft, which is much faster than filling five forms. That tab stays locked until this listing has no errors.

There are two ways to get the images in:
- **Claude in Chrome:** I upload the images from the `suprgut-flipkart/upload/` folders myself, then add the variants.
- **You upload them:** use the "Upload Photo" button in the browser pane. At minimum, add `1_Front.jpg` from `upload/1_kom-gin-1p_ZestyGinger`, then tell me and I'll continue.

---

## User

Use Claude in Chrome

---

## Assistant

I've opened a Flipkart Seller Hub tab in your Chrome, but Chrome isn't signed in to your seller account, so it went to the public "Become an Online Seller" page. Your sign-in in the app's built-in browser doesn't carry over to Chrome.

Please click **Login** on that page and sign in yourself, including the password and any OTP. I won't type those. When you've signed in, I'll:

1. Open the kom-gin-1p draft.
2. Upload the Ginger images from `suprgut-flipkart/upload/1_kom-gin-1p_ZestyGinger`.
3. Use the Variant tab to add the other 3 flavours and the two 4-packs.

Nothing will go to QC until you've reviewed each listing.

---

## User

Signed in

---

## Assistant

Signed in, and the Ginger draft is open in Chrome. Uploading the front image to the Front View slot.

---

## Assistant

Chrome can only upload files from this session's working folder. I'll copy the upload images into it.

---

## Assistant

Front View is uploaded and shows a green check. Next, the Nutritional, FSSAI, Veg mark, Ingredients, Sales package and full label images, each into its own slot.

---

## Assistant

Five Ginger images are in. Now the Sales Package image and the full label.

---

## Assistant

Six slots are filled. Adding the full-label image to the extra slot.

---

## Assistant

All 7 Ginger images are uploaded. Saving, then reopening to try the Variant tab.

---

## Assistant

Flipkart only lets this category's variants differ by quantity in ml, not by flavour or pack size, so the Variant tab won't work for the others. I'll check whether the draft can be copied instead.

---

## Assistant

The KO001 listing is in a different category, "energy_sport_drink_mix", and failed only on non-compliant words, with no wrong-category flag. Reading its content to work out which words caused it.

---

## Assistant

The Zesty Ginger single-can listing (kom-gin-1p) is finished as a draft: all fields are filled, the tax code is GST_40, and all 7 images are uploaded. It shows no errors and hasn't been sent to QC.

I uploaded the images through your Chrome. Chrome can only upload files from this session's working folder, so I copied the images to `fk_upload/` in that folder. The originals in `suprgut-flipkart/upload/` are unchanged.

**Things I found along the way:**
- **The other 5 listings need their own forms.** The Variant tab in this category only allows variants that differ by quantity in ml, not by flavour or pack size. The only option in the draft's menu is Delete, so it can't be copied either.
- **There's already a failed SuprGut Jasmine listing.** Seller Hub has an earlier "2 Variants" listing with SKUs **kom-jas-1p and kom-jas-4p**, which failed QC for three reasons:
  - "Listed in the wrong vertical". It was also in Drinks & Juices.
  - Manufacturer name, address and consumer-care contact weren't visible in the images.
  - "Words prohibited by the compliance guidelines". Flipkart doesn't say which words.
- **Drinks & Juices should still work.** A competitor's kombucha (Sbooch) is live on Flipkart in Food Products > Fruit Juice. The old rejection was probably caused by that listing's content or images. Our drafts include the full-label image with the Taramani address and contact details, which should fix the second problem.
- **The prohibited words are still unknown.** The other failed listing, KO001 ("energy_sport_drink_mix"), has almost no text and still got a non-compliant-words rejection. The trigger may be text in the images or even the brand name "SuprGut". We'll only know once the Ginger listing goes through QC.

**What's left:** new drafts for Misty Mint, Hibiscus & Rose and the Ginger 4-pack, plus the two Jasmine listings. If I fix the existing Jasmine listing, those SKUs won't be duplicated. If you'd rather start fresh, I'd need to create new drafts or delete the old one.

One option to consider: send just the Ginger listing to QC first to find out which words Flipkart flags before I fill in the other five. I won't send anything until you've reviewed it.

---

## User

Fix existing Jasmine

---

## Assistant

Removing the old "energy drink", "prebiotic" and "probiotic" keywords and replacing them with the same keyword set as the Ginger draft.

---

## Assistant

Commas work as separators here, which speeds things up. Adding key features next.

---

## Assistant

Keywords and key features are in. Now usage, storage, description and the other text fields.

---

## Assistant

The description typing timed out partway through. Checking what was entered.

---

## Assistant

The description went in fully. The Caloric Value field reads "2870" because the old value 28 was still in it, so I'm correcting it to 70.

---

## Assistant

Storage already says "Refrigerate for best taste", which is fine, so I'm leaving it. Next I'll check the Price & Stock tab values.

---

## Assistant

This tab has a "copy values from one of your old SKUs" option, which will make the remaining new listings faster. Checking this listing's current values.

---

## Assistant

All the price-tab values are correct now. Next, the description tab: the model name and the full nutrition list.

---

## Assistant

Nutrition is complete. Checking the new error on the price tab.

---

## Assistant

This listing already has a manufacturing date, so it needs Shelf Life filled in after all. Putting 3 months back.

---

## Assistant

Each slot has to be cleared before it can take a new image, so I'm removing the old Front View image first.

---

## Assistant

Both images are added, so this listing now has 8. The old images still show red markers from the last QC failure, which should clear when it's resubmitted. Saving.

---

## Assistant

I've fixed the existing Jasmine Bliss single-can listing (kom-jas-1p) and saved it ("Changes saved!"). It hasn't been sent to QC.

**What I changed, addressing the old QC failures:**
- **Prohibited words:** removed the keywords "probiotic", "prebiotic" and "energy drink", which were the most likely cause. The wrong-category flag probably came from "energy drink" too. The keywords now match the Ginger draft.
- **Missing manufacturer details:** added the full-label image (address and contact details) and a lifestyle shot, so the listing has 8 images. I kept the 6 existing images, including your real Jasmine product photo. Flipkart warned that removing a photo can't be undone, and I couldn't find those originals on your computer.
- **Copy:** replaced the description, added the 5 key features, usage instructions and box contents, and set the model name to "Kom-Cha Jasmine Bliss".
- **Details:**
  - Selling price ₹220 → ₹179, stock 47 → 50, national handling fee ₹8 → ₹0, height 13 → 13.5 cm.
  - Manufacturer and packer now use the Taramani label address.
  - Nutrition now has all 6 values per 100 ml.

**Things to know:**
- **HSN:** this listing has HSN 22029990 typed in directly, and Flipkart accepted it even though it isn't in their lookup list. That code matches your 40% GST, so I'll switch the Ginger draft from 22029090 to 22029990 for consistency.
- **Expiry:** this listing has a manufacturing date of 10 Oct 2026. With a 3-month shelf life, Flipkart will treat it as expiring around 10 Jan 2027. Update the date when you send a fresh batch.
- **EAN:** the old listing gave a Jasmine single-can EAN, 8908032012003, which we were missing. I'll add it to the workbook.
- **Still to do:** the Jasmine 4-pack (kom-jas-4p) is a separate row under this listing and still has its old values. Misty Mint, Hibiscus & Rose and the Ginger 4-pack still need new drafts. The "copy values from an old SKU" option on the price tab should make those faster.

---

## User

Yes, continue

---

## Assistant

Price and fees are fixed. Now the manufacturer and packer address.

---

## Assistant

The description-tab error has cleared. Next, the 4-pack's copy on the Additional Description tab.

---

## Assistant

The description is in. Now replacing the 4-pack's old keywords and fixing its box contents.

---

## Assistant

The auto-title reads "(4 x 62.5 ml)", so Flipkart treats Quantity as the total for the pack. I'll change the 4-pack quantity to 1000 ml after this step. Replacing the keywords now.

---

## Assistant

Fixing the Jasmine 4-pack now: Items Included is set to "4 x 250 ml cans", and next I'm changing Quantity to 1000 ml.

---

## Assistant

Quantity on the Jasmine 4-pack is now 1000 ml. Next I'm uploading its single-can and full-label images.

---

## Assistant

Jasmine 4-pack saved ("Changes saved!"). I've started a new draft for the Ginger 4-pack and am uploading its images now.

---

## Assistant

Uploading the Ginger 4-pack images: 3 of 8 done.

---

## Assistant

All 8 images are in. Now filling the Price, Stock and Shipping tab.

---

## Assistant

Using the "copy from old SKU" option with the Jasmine 4-pack (kom-jas-4p), which has the same pack spec.

---

## Assistant

The copy option returns nothing for unpublished SKUs, so I'll fill the fields by hand.

---

## Assistant

Filling the Ginger 4-pack price and shipping fields: SKU, price, stock and fees are done, and package dimensions are next.

---

## Assistant

Price tab mostly filled (Fulfilment: Seller, Shipping: Flipkart, GST_40, India). Setting Procurement type next.

---

## Assistant

Price tab saved (18/22). Now on Product Description, pulling the Ginger nutrient values from the single-can draft so the two match.

---

## Assistant

I have the Ginger values (Type Herbs, Dietary NA, refiner Ginger, the same nutrients). Filling the Product Description tab now.

---

## Assistant

Ginger 4-pack: model, quantity 1000 ml, ingredients, nutrients, flavour, FSSAI, Type and Dietary are filled. Setting the remaining dropdowns now.

---

## Assistant

Product Description is complete. Moving on to the Additional Description tab.

---

## Assistant

Description typed (Flipkart's editor is slow, which caused the timeout). Checking all fields on this tab.

---

## Assistant

Ginger 4-pack saved as a draft. Starting Misty Mint next. First I'm checking which stock figure the Ginger single used.

---

## Assistant

The Mint lifestyle image has garbled AI label text (misspelt ingredients, a wrong address), so I'm leaving it out and uploading the other 7.

---

## Assistant

Mint images uploaded (7). Filling the Price tab now.

---

## Assistant

You've hit your usage limit, so I've stopped partway through. Nothing has been sent to QC.

**Done:**
- **Jasmine 4-pack (kom-jas-4p):** fixed and saved.
  - Quantity is now 1000 ml, so the title should read "4 x 250 ml" instead of "4 x 62.5 ml".
  - Items Included is now "4 x 250 ml cans".
  - The single-can and full-label images are added.
- **Ginger 4-pack (kom-gin-4p):** new draft, saved.
  - 8 images uploaded, and all 16 required Product Description fields filled.
  - Price ₹489 (MRP ₹900), stock 10, GST_40, HSN 22029990, EAN 8908032012072.
  - Title is "Kom-Cha Zesty Ginger (4 x 250 ml)".
- **Misty Mint (kom-mint-1p):** a new draft exists with 7 images uploaded. The price, description and other fields are still empty.

**Left to do:**
- **Misty Mint:** fill the price, description and additional fields. Ingredients go in as on the label, with "Dried Mint Leaves". Price ₹179, MRP ₹250.
- **Hibiscus & Rose (kom-hnr-1p):** the whole listing.
- **Ginger single can:** change its HSN to 22029990.
- **Workbook:** update the GST/HSN note and add the Jasmine EANs.
- **Your review:** you look over every listing before anything goes to QC.

**Things you should know:**
- **Mint lifestyle photo:** I didn't upload it. It's AI-generated, and the label text is garbled: "Statter Culture", "Dried Dried Mint Leaves", made-up nutrition figures and a wrong address. QC would likely fail it, and it would mislead buyers.
- **"Organic" ingredients:** the ingredient lists say "Organic Cane Sugar" and "Organic Green Tea", copied from the label, while the listing's Organic field is "No". If those ingredients aren't certified organic, the wording could cause trouble at QC.
- **Storage text:** the Ginger listings say "Store in a cool dry place… or keep refrigerated". The product is unpasteurized, so "Keep refrigerated" alone may be safer.

When you're ready, say "continue" and I'll pick up at the Misty Mint price tab.

---

## User

go ahead and complete everything

---

## Assistant

Filling the Misty Mint price/shipping tab. Fixing the package dimensions, which shifted while typing.

---

## Assistant

Setting the Mint dropdowns now: status, fulfilment, procurement, shipping, tax and country.

---

## Assistant

Mint price tab is complete. Next is Product Description.

---

## Assistant

Mint fields are mostly set. Choosing the refiner flavour (Mint) and checking that Type and Dietary picked the right values.

---

## Assistant

Product Description is complete. Moving on to Additional Description.

---

## Assistant

Mint is complete. Saving it.

---

## Assistant

Mint saved. Starting Hibiscus & Rose; first I'm reading its ingredients label.

---

## Assistant

HnR images uploaded (7). Filling its Price tab now.

---

## Assistant

HnR price tab: core fields and dropdowns are set. Now fulfilment, minimum order quantity and dimensions.

---

## Assistant

Same layout as Mint, so I'm reusing those coordinates.

---

## Assistant

HnR price tab is complete. Moving on to Product Description.

---

## Assistant

HnR nutrition matches the others. Filling Product Description.

---

## Assistant

HnR Product Description is filled. Moving on to Additional Description, the last tab.

---

## Assistant

HnR is complete (title: "Kom-Cha Hibiscus & Rose (250 ml)"). Saving it.

---

## Assistant

All four new drafts are saved. Next: switching the Ginger single can's HSN to 22029990.

---

## Assistant

Ginger single can now uses HSN 22029990. Updating the workbook next.

---

## Assistant

All six Flipkart listings are now filled in and saved. Nothing has been sent to QC.

| SKU | Status | Price / MRP | Images | Notes |
|---|---|---|---|---|
| kom-gin-1p | Draft | ₹179 / ₹250 | 7 | HSN switched to 22029990 |
| kom-gin-4p | Draft | ₹489 / ₹900 | 8 | Title "Kom-Cha Zesty Ginger (4 x 250 ml)", EAN 8908032012072 |
| kom-mint-1p | Draft | ₹179 / ₹250 | 7 | Title "Kom-Cha Misty Mint (250 ml)", ingredient "Dried Mint Leaves" |
| kom-hnr-1p | Draft | ₹179 / ₹250 | 7 | Title "Kom-Cha Hibiscus & Rose (250 ml)", ingredient "Dried Hibiscus & Rose" |
| kom-jas-1p | Fixed and saved | ₹179 / ₹250 | 8 | Still shows the old "QC Failed" until you resubmit it |
| kom-jas-4p | Fixed and saved | ₹579 / ₹900 | 8 | Quantity now 1000 ml; same old "QC Failed" status until resubmitted |

All six use GST_40 with HSN 22029990, a 3-month shelf life, the Taramani manufacturer and packer address, Flipkart pickup with a 1-day dispatch time, and only safe search keywords.

**Things to check before QC:**
- **No EANs for Mint and Hibiscus & Rose:** I couldn't find their barcodes, so those listings go without one. Send them to me if you have them.
- **Mint lifestyle photo left out:** it's AI-generated and the label text is garbled.
- **Organic wording:** the ingredient lists say "Organic Cane Sugar" and "Organic Green Tea", as on the can, while the Organic field is set to No. Keep that wording only if the ingredients really are certified organic.
- **Storage text:** it says "cool dry place… or keep refrigerated". For a live drink shipped without cold storage, "Keep refrigerated" alone may be safer.
- **Jasmine dates:** both Jasmine listings carry a manufacturing date of 2026-10-10, so expiry is around 10 Jan 2027. Update the date with each new batch.
- **Hibiscus & Rose search flavour:** Flipkart's flavour list has no plain "Rose", so this listing is tagged "Hibiscus".

The workbook now has the GST, HSN and Jasmine EANs, plus a status column with each draft's ID and these open questions: `C:\Suraj\Work\Playground\suprgut-flipkart\SuprGut_Flipkart_Listings.xlsx`

---

## User

I'll review first

---

## Assistant

Sounds good. Everything is under **Listings → Listings in Progress → Single Listings** in Seller Hub. Click **Continue** on a row to open it, or **Fix Errors** for the Jasmine group. If you save changes there yourself, use **Save & Go Back**, not **Send to QC**.

When you're done, tell me what to change, or say which listings to send to QC. I'll send only the ones you name.

---

## User

what is the MRP across all marketplaces

---

## Assistant

You're on two marketplaces, Amazon and Flipkart, and the MRP is the same on both.

| Pack | MRP | Selling price |
|---|---|---|
| Single can, 250 ml (all 4 flavours) | ₹250 | ₹179 |
| Ginger 4-pack | ₹900 | ₹489 |
| Jasmine 4-pack | ₹900 | ₹579 |

The Amazon MRPs come from your Amazon upload file, and the selling prices are what Amazon was showing live when I built the Flipkart listings. The Flipkart drafts use the same numbers.

The two 4-packs share an MRP of ₹900 but sell for different prices: Ginger at ₹489 and Jasmine at ₹579. If that gap isn't intentional, I can line them up on Flipkart.

The MRP printed on the can has to match the listing on every marketplace. I haven't checked the can label for a printed MRP, so it's worth confirming that it says ₹250. I don't know about any other marketplace you might be selling on.

---

## User

can you make sure that is the case on kirana app as well.

---

## Assistant

I can't find any earlier work on a kirana app in this session or your other sessions, so I don't know which app you mean or how it's set up.

Which one is it? For example, is it a seller dashboard you sign in to on the web (an ONDC seller app, JioMart or a distributor portal), or a phone-only app? If it's on the web, send me the link. I'll open it in Chrome, you sign in, and I'll check that every SKU has MRP ₹250 for the single can and ₹900 for the 4-packs. I'll fix any that don't match, and show you each change before I save it.

If it's a phone-only app, I can't reach it. In that case I'll give you a checklist of the values to set.

---

## User

we need to ensure the same information is propogated to instamart as well. use the last 4 images created on downloads folder and push it to the drive in the instamart catalog. Update MRP to 250, but dont change anything else. If you see any discrepencies, make a list and let me know, we can take action one by one

---

## Assistant

I haven't uploaded anything yet. The new images do raise the MRP, but they also change other label details, and you asked me not to change anything else.

The Instamart catalog is the Drive **Images** folder, with one subfolder per flavour (Ginger, Mint, Jasmine, HnR). Each subfolder has an `*_Expiry_View.png` showing the back of the can, with MRP ₹149 and ₹0.60/ml. The 4 newest files in Downloads (`Gemini_Generated_Image_j223goj223goj223*.png`) are Gemini redraws of those images, changed to MRP ₹250 and ₹1.00/ml. That part is correct. But Gemini redrew the whole label, so other printed details changed too.

**Discrepancies: new image vs the current catalog image**

| # | Flavour | What changed |
|---|---|---|
| 1 | Hibiscus & Rose | FSSAI number reads **12435999…**; the correct licence is 12425999000674 |
| 2 | Hibiscus & Rose | Manufacturer reads **"SagoFoods"**; the address "75/20 … Tarament, Channal - 096620" and the email "admin@sepogut.com" are wrong |
| 3 | Hibiscus & Rose | The price sticker has an **extra "₹1.50"** line above ₹1.00, and "MRP" reads "MEP" |
| 4 | Hibiscus & Rose | Storage now says "within **3** days of opening"; the old image said 5 |
| 5 | Ginger | The barcode digits read **8 500032 012010**; the real EAN is 8908032012010 |
| 6 | Ginger | Manufacturer, sticker labels ("Baick No.", "MBLDI") and the nutrition panel are unreadable gibberish |
| 7 | Mint | Nutrition values changed: Energy "26 Mcal" (was 28 Kcal), Total Fat **2g** (was 0g), "Vitamin **B** 10mg" (was Vitamin D 0), Potassium **30mg** (was 0) |
| 8 | Mint | Manufacturer reads "Sepdhuods" (was SuprFoods), and "Pasteurisation" is misspelt |
| 9 | Jasmine | **Total Sugars 8.8g** (was 6.8g), Carbohydrate "75" (was 7g), "Jesmine Flower", "Flberesl Water" |
| 10 | Jasmine | Manufacturer reads "SupePonds", email "admin@supegut.com", plus "Espiry" and "Unit Preee" |

**Existing catalog issues, not caused by the new images**

| # | Item | Issue |
|---|---|---|
| 11 | `Ginger_Instapic.png` | Its back label lists **"Dried Jasmine Flower"**, not Ginger |
| 12 | Shelf-life dates | These images show 1 Nov 2026 to 30 Jan 2027, but the Flipkart Jasmine listings use a manufacturing date of 10 Oct 2026 |
| 13 | Instamart portal MRP | I found no Instamart price sheet in Drive, only images, so I haven't checked the MRP in Instamart's own seller system |

**My recommendation:** don't upload the Gemini images. Your clean label artwork (`Fermented Tea_Ginger.png` and the others in the same folders) has the correct manufacturer, FSSAI number, EAN and nutrition values, and an empty space where the MRP sticker goes. Editing only the sticker on the current `*_Expiry_View.png` images, so they read ₹250 and ₹1.00, would change the MRP and nothing else.

---

## User

Edit only MRP on old

---

## User

[Request interrupted by user for tool use]

---

## User

the images are already altered. Just remove the gemini logo. But login to instamart and update it

---

## Assistant

The Gemini logo is removed from all 4 images; cleaned copies are in `instamart_upload/`. Now opening Instamart's seller portal in Chrome.

---

## Assistant

I haven't uploaded anything to Instamart or changed any MRP yet, because I couldn't find the right portal. partner.swiggy.com is Swiggy's portal for restaurants (Food Delivery and Dineout), and nothing there leads to the Instamart seller catalog.

The 4 images are ready, with the Gemini logo removed and nothing else changed:
- [Mint_Expiry_View.png](instamart_upload/Mint_Expiry_View.png)
- [Jasmine_Expiry_View.png](instamart_upload/Jasmine_Expiry_View.png)
- [Ginger_Expiry_View.png](instamart_upload/Ginger_Expiry_View.png)
- [HnR_Expiry_View.png](instamart_upload/HnR_Expiry_View.png)

You can either send me the link you use to log in, or open the portal in the Chrome tab I'm using and sign in yourself. After that, for each kombucha product I'll:
1. Upload its image.
2. Set the MRP to ₹250 and change nothing else.
3. Show you the result before anything is saved or submitted.

---

## User

I'll open it in Chrome

---

## Assistant

The only page open in my Chrome tab is still the Swiggy restaurant login (partner.swiggy.com), so I can't see the Instamart portal yet. Open the portal in that same tab, which is in the Claude tab group, and sign in. Then let me know.

Once you're in, I'll find the kombucha listings. For each one I'll upload its cleaned image and set the MRP to ₹250, and I'll check with you before saving or submitting anything.

---

## User

Signed in

---

## Assistant

Checking the Ginger listing on Instamart now. It is flagged "Rework Requested" (needs shelf-life images; multiple EANs in images). Looking at its image section next.

---

## Assistant

Instamart pulls the images straight from the Drive folder linked on each listing, so updating images means putting them in Drive. Checking why the other three listings failed.

---

## Assistant

I haven't changed anything on Instamart yet. Only one of the four kombucha listings can be edited right now, and that one has a problem with its new image. All four are new-product requests from 29 Oct, and none of them is live.

| Listing | Status | Instamart's reason | Can I edit it? |
|---|---|---|---|
| Zesty Ginger | Action Needed | Shelf-life images needed, and the images show more than one EAN | Yes |
| Jasmine Bliss | Failed | The category path "Fermented Tea" doesn't exist on Instamart | No, it has to be resubmitted |
| Misty Mint | Failed | Same category error (checked for Jasmine; the list shows the same "Failed" status) | No, it has to be resubmitted |
| Hibiscus & Rose | Failed | Same category error (checked for Jasmine; the list shows the same "Failed" status) | No, it has to be resubmitted |

Instamart doesn't take image uploads on the listing itself. It reads them from the Google Drive folder linked on each listing, which is the Ginger folder in the Drive Instamart catalog. So updating images means adding them to that Drive folder.

**Problems with Ginger:**
1. **Barcode conflict:** the new Gemini Ginger image shows the barcode **8 500032 012010**, but the listing's EAN is **8908032012010**. Instamart's reason for sending it back was "Multiple Different EANs are in Images", so adding this image as it is will probably get it sent back again. I can patch the barcode area in the image to show the correct EAN.
2. **Price fields:** the MRP is currently ₹189 and the selling price ₹149. Following your rule, I'd change only the MRP to ₹250, which leaves the selling price at ₹149. Flipkart and Amazon sell at ₹179.
3. **Saving needs a resubmit:** the only way to save the change is the "Resubmit for Approval" button. I'll show you the filled form before clicking it.

**The three Failed listings:** they're read-only, so the MRP can't be changed on them. They need resubmitting under a category Instamart accepts instead of "Fermented Tea", which we can handle one at a time.

---

## User

Fix barcode, then MRP

---

## Assistant

My first barcode script got stuck on a stray shell command, so I'm stopping it and running it again.

---

## Assistant

The barcode on the Ginger image now shows the real EAN, 8908032012010, encoded to the EAN-13 standard. Next I'll add the image to the Ginger Drive folder as a new file, leaving the old one untouched.

---

## Assistant

Uploaded to the Ginger Drive folder. Now setting the MRP to ₹250 on the Instamart Ginger form, without resubmitting.

---

## Assistant

Ginger is ready to resubmit on Instamart, but I haven't clicked "Resubmit for Approval" yet.

**What I changed:**
- **Barcode:** I replaced the wrong barcode on the Ginger image with a correctly encoded one for **8908032012010**, which matches the listing. I couldn't scan-test it because no barcode reader is installed here, but the new image looks right. It's saved locally as [Ginger_Expiry_View.png](Ginger_Expiry_View.png).
- **Drive:** I added it to the Ginger folder, the one the Instamart listing pulls from, as a new file, [Ginger_Expiry_View_MRP250.png](https://drive.google.com/file/d/1R3i6Qz8I9IkJDfQRL6Tm2bTj8mE_h7Wg/view). Nothing was overwritten or deleted.
- **Instamart:** I changed the MRP from ₹189 to **₹250**. Nothing else is changed, and the portal shows "1 change made".

| Field | Value |
|---|---|
| EAN | 8908032012010 |
| HSN | 22029990 |
| Shelf life | 90 days |
| MRP | **₹250** (was ₹189) |
| Selling price | ₹149 (not changed) |
| Cost price | ₹119.20 (not changed) |

**Before resubmitting:** the old Expiry View image, which shows ₹149, is still in the same Drive folder. Instamart sent Ginger back the first time because the images showed different EANs. With both images there, the reviewers would see two different MRPs. My recommendation is to move the old image into an "Old" subfolder (a move, not a delete) and then resubmit.

The three listings that failed on the "Fermented Tea" category error (Jasmine, Mint, Hibiscus & Rose) are next, one at a time, after Ginger.

---

## User

Move it, then resubmit

---

## Assistant

The Drive connector isn't allowed to move files it didn't upload, so I'll move the old image through Drive in Chrome instead.

---

## Assistant

Still moving the old ₹149 Ginger image out of the folder in Drive; the list still shows it, so I'm checking whether the move went through.

---

## Assistant

The old image is now in Old_Ginger. Back on Instamart, I'm entering the MRP again (leaving the page cleared it) and then resubmitting.

---

## Assistant

Ginger has been resubmitted on Instamart with the MRP at ₹250, and the portal showed a "Submitted" confirmation. The dashboard counts didn't refresh straight away, so I haven't seen its status change yet.

**What changed:**
- **Instamart form:** only the MRP, from ₹189 to ₹250. The selling price is still ₹149, the cost price ₹119.20, and the EAN 8908032012010.
- **Ginger Drive folder:** the shelf-life image is now only the new one, Ginger_Expiry_View_MRP250.png, with the ₹250 MRP and the correct barcode.
- **Old ₹149 image:** moved to a new folder, Images/Old_Ginger, outside the folder Instamart reads. The Drive connector wasn't allowed to move a file it didn't upload, so I did it through Drive in Chrome. Drive warned that anyone with access through the Ginger folder would lose access to that file, which is what we wanted.

**Still open:**
- **The three failed listings:** Jasmine, Mint and Hibiscus & Rose still fail because Instamart has no "Fermented Tea" category. They're read-only, so they'll each need a new submission under a category that exists.
- **Other Ginger images:** `Ginger_Instapic.png` is still in the Ginger folder, and it lists Jasmine ingredients. It may also show a barcode for another product, which Instamart could flag again as "multiple EANs". I didn't touch it; it's worth checking before the reviewers look again.

---

## User

Yes, start with Jasmine

---

## Assistant

Now looking at the category dropdowns, starting with Cold Drinks and Juices.

---

## Assistant

"Ice Tea and Kombucha" exists as a category. Checking what's under it.

---

## Assistant

I found a valid path, Cold Drinks and Juices > Ice Tea and Kombucha > Kombucha. Checking the L4 options now.

---

## Assistant

Switching the category from Kombucha to Cold Drinks: I'll use Cold Drinks and Juices > Soft Drinks and check which L3 and L4 options it offers.

---

## Assistant

Using Soft Drinks for everything, as you asked. Under Soft Drinks > Soft Drinks the L4 list came back empty, so I'm checking whether it just hadn't loaded.

---

## Assistant

Soft Drinks > Soft Drinks has no L4 options at all, which is why "Fermented Tea" failed. Checking the L4 lists under the other Soft Drinks L3s.

---

## Assistant

Soft Drinks > Flavoured Soft Drinks has proper L4s, including "Flavoured" and "Ginger". Selecting Flavoured for Jasmine, then getting Jasmine's original values from the portal's data in a second tab.

---

## Assistant

Still looking for Jasmine's original listing values. The failed page doesn't show them, so I'm checking the data the page loads behind the scenes.

---

## Assistant

I couldn't get at the stored data, so I'll build Jasmine from the Ginger listing (same can and pack) plus the Jasmine details in the Flipkart sheet.

---

## Assistant

The Jasmine image's barcode already reads the correct 8908032012003, so it needs no fix. Uploading it to the Jasmine Drive folder next.

---

## Assistant

Uploaded. Now moving the old ₹149 Jasmine image into Old_Jasmine through Drive in Chrome, the same way as Ginger.

---

## Assistant

Confirming the move of the old ₹149 Jasmine image into Old_Jasmine. After that I'll fill in the new Jasmine product form.

---

## Assistant

Old image moved. Filling in the Jasmine form now.

---

## Assistant

The basics are filled in (EAN, HSN, size, weight, chilled storage). Now entering the prices and the Drive image link.

---

## Assistant

The description came out garbled because characters were dropped while typing, and the margin field didn't take. Fixing both.

---

## Assistant

The new Jasmine request is filled in on Instamart under Soft Drinks, as you asked, but not submitted yet. To submit it I need to tick "I acknowledge the margin % and cost price", and I'll only do that once you say yes.

**Category:** Cold Drinks and Juices > Soft Drinks > Flavoured Soft Drinks > Flavoured. The old path ended in "Fermented Tea", which doesn't exist, and Soft Drinks > Soft Drinks has no L4 options at all, so this was the closest valid Soft Drinks path.

| Field | Value |
|---|---|
| Item name | SuprGut Kom-Cha Jasmine Bliss Fermented Tea |
| Description | Taken from the Flipkart sheet. Typing it dropped characters, so I set it directly and checked it matches word for word. |
| Quantity | 250 ml |
| Country of origin | India |
| Shelf life | 90 days |
| EAN | 8908032012003 |
| HSN | 22029990 |
| Size | 6 × 6 × 13.5 cm |
| Weight | 250 g |
| Case size | 24 |
| Storage | 0 to +4 °C |
| **MRP** | **₹250** |
| Selling price | ₹149 |
| Margin | 20% (worked out by the portal) |
| Cost price | ₹119.20 (worked out by the portal) |
| Images | Jasmine Drive folder |

**In Drive:**
- The new Jasmine image is in the Jasmine folder. Its barcode already read 8908032012003, so it needed no fix.
- The old ₹149 image is in Images/Old_Jasmine.

**Things to check before you say yes:**
- **Prices:** the old Jasmine request's values aren't visible any more. I used the same selling price and cost as Ginger on Instamart (₹149 and ₹119.20), not the ₹179 you sell at on Amazon and Flipkart.
- **Product name:** it still says "Fermented Tea", even though the category is now Soft Drinks.
- **Ginger:** the request I resubmitted earlier still uses the "Fermented Tea" category, so it will probably fail the same way. It needs to move to Soft Drinks > Flavoured Soft Drinks > Ginger.
- **Mint and Hibiscus & Rose:** they still need their own new requests, done the same way.

---

## User

i submitted it, go ahead with the next one

---

## Assistant

The Mint image shows barcode 8908032012027, which is a valid EAN-13. The Flipkart sheet has no Mint EAN, so I'm checking the old Mint image in Drive to see whether it carries the same number.

---

## Assistant

The old Mint image has no readable barcode, so Mint's EAN isn't confirmed anywhere. I'll prepare everything else and ask you about the EAN before submitting.

---

## Assistant

Moving the old ₹149 Mint image (third row) into Old_Mint.

---

## Assistant

The old Mint image is in Old_Mint. Opening a new Instamart product form for Mint.

---

## Assistant

Jasmine's new request shows on the dashboard (5 requests in total now). Setting Mint's category.

---

## Assistant

Category is set. Now the text and price fields, leaving the EAN blank for now.

---

## Assistant

The Mint form is filled in on the Instamart portal but not submitted. The only open field is the EAN.

Your Jasmine request went through. The dashboard now shows 5 requests.

**Mint form:** it uses the same Soft Drinks category as Jasmine (Cold Drinks and Juices > Soft Drinks > Flavoured Soft Drinks > Flavoured). The values are the same as Jasmine, except for the name, description and Drive link:

| Field | Value |
|---|---|
| Name | SuprGut Kom-Cha Misty Mint Fermented Tea |
| Description | From the Flipkart sheet, checked against it in full |
| Quantity, origin, shelf life | 250 ml, India, 90 days |
| HSN | 22029990 |
| Size, weight, case | 6 × 6 × 13.5 cm, 250 g, case of 24 |
| Storage | 0 to +4 °C |
| **MRP** | **₹250** |
| Selling price | ₹149 |
| Margin and cost | 20% and ₹119.20, filled in by the portal |
| Images | Mint Drive folder |
| **EAN** | **blank for now** |

**Drive:** the new Mint image is in the Mint folder, and the old ₹149 one is in Images/Old_Mint.

**The EAN question:** the Gemini Mint image shows the barcode **8908032012027**. It's a valid EAN-13 and fits your numbering: Jasmine is …012003, Ginger …012010 and the Jasmine 4-pack …012041. I couldn't confirm it anywhere, though. The Flipkart sheet has no Mint EAN, and the old Mint image's barcode isn't readable. If it's wrong, Instamart may send Mint back the way it did Ginger, for an image that doesn't match the listing.

Once you answer, I'll fill in the EAN or leave it blank. Then you tick the margin acknowledgement and submit, as you did for Jasmine.

---

## User

Yes, use it

---

## Assistant

I've added 8908032012027 as Mint's EAN on the Instamart form, so the form is complete. All that's left is for you to tick "I acknowledge the margin % and cost price" and click **Submit NPI Request** in the Instamart tab, the same as you did for Jasmine.

The Flipkart Mint listing (REQQ6OT98NAJJTLTLH) still has no EAN. Now that you've confirmed the number, it can go there too.

Once Mint is in, I'll do Hibiscus & Rose next. After that, Ginger needs moving from the "Fermented Tea" category to Soft Drinks > Flavoured Soft Drinks > Ginger.

---

## User

Submitted, do HnR

---

## Assistant

The HnR image shows barcode 8908032012034, which is also a valid EAN-13 in your numbering. I'll ask you about it at the end, as I did for Mint. Moving the images in Drive now.

---

## Assistant

Old HnR image is the 4th row, same layout as Jasmine. Moving it to Old_HnR.

---

## Assistant

The old HnR image is now in Old_HnR. Filling the HnR form next.

---

## Assistant

Mint's request is on the dashboard (6 in total now). Opening the form for HnR.

---

## Assistant

Category and basics are set. Now prices and the Drive link.

---

## Assistant

The Hibiscus & Rose form is filled in on Instamart but not submitted. The EAN is the only blank field. Your Mint request went through: the dashboard now shows 6 requests.

**HnR form:** it uses the same category as Jasmine and Mint (Cold Drinks and Juices > Soft Drinks > Flavoured Soft Drinks > Flavoured). Everything matches the other two except these fields:

| Field | Value |
|---|---|
| Name | SuprGut Kom-Cha Hibiscus & Rose Fermented Tea |
| Description | From the Flipkart sheet, checked in full |
| **MRP** | **₹250** |
| Images | HnR Drive folder |
| **EAN** | **blank for now** |

The rest is the same: 250 ml, 90 days, HSN 22029990, 6 × 6 × 13.5 cm, 250 g, case of 24, 0 to +4 °C, and ₹149 selling price with a 20% margin and ₹119.20 cost.

**Drive:** the new HnR image is in the HnR folder, and the old ₹149 one is in Images/Old_HnR.

**EAN:** the HnR image shows **8908032012034**. It's a valid EAN-13 that fits your numbering. It's next after Mint's …012027 and just before the Jasmine 4-pack's …012041.

**The HnR image has the most errors of the four,** and you accepted it as-is earlier:
- The FSSAI number reads 12435999… instead of 12425999000674.
- The manufacturer reads "SagoFoods", and the address and email are wrong.
- There's an extra "₹1.50" line, and "MRP" reads "MEP".
- Storage says 3 days.

Instamart's review team may flag the FSSAI number or the manufacturer name.

Once you answer, I'll fill in the EAN or leave it blank. Then you tick the margin acknowledgement and submit. After HnR, Ginger is the last one: its live request still uses the "Fermented Tea" category.

---

## User

Yes, use it

---

## Assistant

I've added 8908032012034 as the Hibiscus & Rose EAN, so its Instamart form is complete. Next you need to tick "I acknowledge the margin % and cost price" and click **Submit NPI Request** in the Instamart tab.

The Flipkart HnR listing (REQLVA3XJXTXXNVKVQ) still has no EAN. Now that you've confirmed this number, it can go there too.

After that, Ginger is the last one. Its live request still uses the "Fermented Tea" category, which Instamart doesn't have, so it will probably fail like the other three did. Ginger's fields were editable earlier, so it may be enough to change its category to Soft Drinks > Flavoured Soft Drinks > Ginger and resubmit, rather than starting a new request.

---

## User

attribute validation failed: product_description: 1 error occurred:
* Attribute values [`SuprGut Kom-Cha Hibiscus & Rose is fermented tea made the simple way: unpasteurized, with nothing artificial. Hibiscus gives it a deep, tart edge and a natural rosy colour, while rose brings a soft, fragrant lift. Underneath is the gentle tang of slow fermentation, so it comes across tart and floral rather than sweet or syrupy.`] have unsupported HTML tags or a non-anchor tag has an inline style or the format is invalid. The supported HTML tags are "p", "a", "strong", "ul", "li"

---

## Assistant

The problem is the "&" in "Hibiscus & Rose". Instamart reads the description as HTML, and a bare "&" isn't valid there. Jasmine and Mint had no "&", which is why they went through. I'll change it to "and" in the description and leave everything else as it is.

---

## Assistant

I've fixed the Hibiscus & Rose description in the Instamart form. You can click **Submit NPI Request** again; the margin box should still be ticked.

**What caused the error:** Instamart reads the description as HTML, where a plain "&" isn't valid. Jasmine and Mint had no "&" in their descriptions, so they went through.

**What I changed:**
- **"&" in the description:** it now says "Hibiscus and Rose". The product name still says "Hibiscus & Rose", because the error was only about the description.
- **The last sentence:** it had dropped off the description by the time you submitted. I don't know whether it was removed on purpose. I put it back exactly as it was ("It's vibrant enough to stand out and easy enough to drink every day.") because Mint's description has a similar "It's" and was accepted. If the error comes back, that sentence is the next thing to remove.

The rest of the form is as you last saw it: EAN 8908032012034, MRP ₹250, selling price ₹149, and the HnR Drive link.

---

## User

Submitted, do Ginger

---

## Assistant

HnR went through; all three new requests are Pending. Ginger is Pending too, so I'm checking whether it can still be edited.

---

## Assistant

HnR went through. Jasmine, Mint and Hibiscus & Rose now each have a new Pending request under Soft Drinks, all with MRP ₹250.

**Ginger can't be edited right now.** Its resubmitted request is Pending and read-only, with no fields or buttons. Its category is still Cold Drinks and Juices > Soft Drinks > Soft Drinks > Fermented Tea. That's the path that made the other three fail with "category path does not exist", so Ginger will very likely fail the same way.

**Options:**
1. **Create a new Ginger request now** under Soft Drinks > Flavoured Soft Drinks > Ginger, the same way as the other three. The catch: the form says the EAN must be unique, and the old Ginger request already uses 8908032012010. The portal may refuse the new one, or Instamart may flag it as a duplicate. If it's refused, I can submit without the EAN. The field is optional, and the barcode is on the image anyway.
2. **Wait for the old one to fail,** then create the new request. There's no EAN clash this way. But it's slow: the other three took about four weeks to fail (submitted 29 Oct, failed 27 Nov).

I recommend option 1. If the EAN is refused we'll know straight away, and we can still fall back to waiting.

---

## User

New request now

---

## Assistant

Category (Flavoured Soft Drinks > Ginger) and basics are in. Adding the EAN, prices and Drive link.

---

## Assistant

The new Ginger request is filled in on Instamart but not submitted yet. To submit it, tick "I acknowledge the margin % and cost price" and click **Submit NPI Request**.

**Category:** Cold Drinks and Juices > Soft Drinks > Flavoured Soft Drinks > **Ginger**. This replaces "Fermented Tea", which made the other three fail.

The other fields match Jasmine, Mint and Hibiscus & Rose. The ones specific to Ginger are:

| Field | Value |
|---|---|
| Name | SuprGut Kom-Cha Zesty Ginger Fermented Tea |
| Description | Same text as the old Ginger request, checked in full (it has no "&") |
| EAN | 8908032012010 |
| **MRP** | **₹250** |
| Images | Ginger Drive folder, which has the corrected-barcode image |

**EAN:** the portal didn't flag 8908032012010 while I filled it in. A duplicate might still be caught when you submit, because the old Ginger request uses the same number. If you get an EAN error, clear the EAN field and submit again. The field is optional, and the barcode is on the image anyway.

**Before Instamart reviews it:**
- **Old Ginger request:** it's still Pending under "Fermented Tea" and will probably fail on its own. I can't withdraw or edit it from the portal.
- **Ginger_Instapic.png:** it's still in the Ginger Drive folder and lists Jasmine ingredients, so the reviewers may flag it.

---

## User

EAN error

---

## Assistant

The form page has closed and the tab is back on the dashboard, so I'm checking whether a Ginger request was created anyway.

---

## Assistant

Nothing was created (still 7 requests), and leaving the page cleared the form. I'm refilling it with the EAN left blank, as planned.

---

## Assistant

The Ginger form is filled in again, this time with the EAN left blank, and it's ready for you to submit. The first try didn't create a request: the dashboard still shows 7. Leaving the page also cleared the form, so I filled it in from scratch.

Everything else is the same as before:
- **Category:** Cold Drinks and Juices > Soft Drinks > Flavoured Soft Drinks > Ginger
- **Prices:** MRP ₹250, selling price ₹149 (margin 20%, cost ₹119.20)
- **Description:** in full, with the HSN, size, weight, case size, storage and the Ginger Drive link

To submit, tick "I acknowledge the margin % and cost price" and click **Submit NPI Request**.

The error showed that 8908032012010 is still tied to the old Ginger request. Once that old request fails and frees up the EAN, it should be added to this new listing, for example through Update Requests after it goes live.

---

## User

move forward with the next one, lets wait until the existing one gets approved

---

## Assistant

OK, we'll leave Ginger until Instamart reviews the existing request. The new Ginger form is filled in but not submitted. It will be cleared once that tab moves to another page, and that's fine because it takes only a couple of minutes to refill.

**Instamart now:**

| Product | Request | Category | MRP |
|---|---|---|---|
| Jasmine Bliss | New, Pending | Soft Drinks > Flavoured Soft Drinks > Flavoured | ₹250 |
| Misty Mint | New, Pending | Soft Drinks > Flavoured Soft Drinks > Flavoured | ₹250 |
| Hibiscus & Rose | New, Pending | Soft Drinks > Flavoured Soft Drinks > Flavoured | ₹250 |
| Zesty Ginger | Old one, Pending | Soft Drinks > Soft Drinks > Fermented Tea | ₹250 |

If the old Ginger request fails on the category, the new form is ready to refill and submit, and its EAN will be free again.

**What's left from your earlier asks:**
- **Kirana app:** you asked to make sure the MRP matches there too. I still don't know which app it is, so I'll need its name or website.
- **Flipkart:** the Mint and Hibiscus & Rose listings have no EAN yet. You've now confirmed 8908032012027 for Mint and 8908032012034 for Hibiscus & Rose, so I can add them. All six Flipkart listings are still waiting for your review before they go to QC.

---

## User

Kirana app MRP

---

## Assistant

I haven't created any accounts yet. I can't type passwords into sign-up forms myself, so you'll need to enter that part.

**What I can do:** open each app's seller sign-up page in Chrome and fill in the business details, including suprfoods.india@gmail.com. At the password, OTP and identity steps, I'll stop and hand over to you.

**What you'll enter yourself:** the password, mobile or email OTPs, and GSTIN, PAN and bank details. These apps all ask for those before you can list anything.

**Change that password:** you've now shared it in this chat, and it looks like it might already be in use elsewhere. A different password for each app is safer.

**What I found about each app:**

| App | Sign-up for brands | Notes |
|---|---|---|
| **Kirana Club** | Self-serve via "Start Selling" on [kirana.club](https://kirana.club/), or email brands@kirana.club | No joining or listing fee. Commission from 3% on sales ([contact page](https://kirana.club/contact)). Reported to be [joining Meesho](https://www.retail-insight-network.com/newsletters/meesho-to-buy-kirana-club). |
| **Udaan** | [udaan.com/sell-on-udaan](https://udaan.com/sell-on-udaan) | Mobile OTP, then GSTIN, PAN and business address ([guide](https://msmeonex.substack.com/p/how-to-register-and-sell-on-udaan-173)) |
| **KiranaPro** | No public brand sign-up found | It runs on ONDC, so you'd likely reach it through an ONDC seller app ([report](https://indiaretailing.com/?p=194376)) |
| **ONDC seller app** | e.g. [Mystore seller registration](https://www.mystore.in/en/topic/seller-registration) | One ONDC listing can also reach KiranaPro |
| **Jumbotail** | No public sign-up found | Probably needs contact with their sales team |

These are B2B or ONDC channels. SuprGut probably isn't listed on any of them yet, so this means setting up new listings with MRP ₹250, not changing an existing price.

The Chrome tab group I was using has closed, so nothing is open right now.

---

## User

Yes, start

---

## Assistant

It opened a new tab, so I'm switching to it.

---

## Assistant

Kirana Club sign-up starts with a mobile number and an OTP, not an email and password. Checking Udaan's first step in the other tab.

---

## Assistant

OK, I've stopped and won't touch anything until you're ready.

**Where things stand:**
- **Kirana Club:** the seller sign-up page is open in Chrome. It starts with your mobile number and an OTP, not an email and password. After that it asks for your GSTIN, warehouse pickup address and bank details. No account exists yet.
- **Udaan:** I couldn't find a seller sign-up on their website. The "Sell on Udaan" page only describes the program, so registering probably means using the udaan app or contacting their team.
- **KiranaPro, Jumbotail and the ONDC seller app:** I haven't started on these yet.

Just say when you want me to continue.

---

## User

i will need to logout and login again

---

## Assistant

Go ahead. Nothing is half-done or waiting to be saved, so logging out won't lose any work.

When you're back, just say "continue" and I'll reopen the Kirana Club seller sign-up (supplier.kirana.club/onboarding). The Chrome tabs may close when you log out, which is fine.

Here's what's waiting:

1. **Kirana Club:** you enter your mobile number and the OTP. I then fill in the business and warehouse details. You enter the GSTIN, bank and any password fields yourself.
2. **Udaan:** register through the udaan app or by contacting their team, since there's no web sign-up.
3. **KiranaPro, Jumbotail and the ONDC seller app:** not started.
4. **Instamart:** Jasmine, Mint and Hibiscus & Rose are Pending with MRP ₹250. Ginger's old request is also Pending, and the new Ginger request is waiting until we see whether the old one is approved.

---

## User

i have logged in, go ahead with everything

---

## Assistant

You're signed in to the Kirana Club seller dashboard, so I'm checking it for existing SuprGut products and their MRPs.

---

## Assistant

The store already exists, with 8 live products. Opening the product list to read their MRPs.

---

## Assistant

That URL is a leftover demo page, not your store. Going back and using the sidebar instead.

---

## Assistant

Kirana Club already has a live SuprGut store, and its MRPs don't match the other marketplaces. I haven't changed anything yet, because on Kirana Club an MRP change can't be made in place.

**What's live now:**

| SKU | Size | MRP now | Should be | Retailer price | Pack size |
|---|---|---|---|---|---|
| kom-jas-1p, kom-gin-1p, akom-min-1p, akom-hnr-1p | 250 ml | ₹179 | **₹250** | ₹134.25 | **2 per pack** |
| kom-jas-4p, akom-gin-4p, kom-min-4p, kom-hnr-4p | 4 × 250 ml | ₹579 | **₹900** | ₹434.25 | 1 per pack |

**How an MRP change works here:** the edit page says changing the MRP, net weight or pack size creates a *new* product. The new product goes to review. Once it's approved, it replaces the live one, which is then delisted. Changing all 8 means 8 new products in review. The current ones keep selling until each replacement is approved.

**Other things that don't line up:**
1. **Pack size on the singles:** all four single cans are set to "2 per pack", so retailers may be getting 2 cans for ₹134.25. Pack size also creates a new product when changed, so it's better to fix it in the same edit as the MRP. That's if it should be 1 per pack. If you really sell the singles in twos here, it's fine as is.
2. **Selling price:** if I change only the MRP, the retailer price stays at ₹134.25 (or ₹434.25 for 4-packs). The retailer margin would then jump from 25% to about 46% on singles and about 52% on 4-packs. The page also says the selling price can only go up by 5% in a single edit.
3. **SKU codes:** three of them start with "akom-" instead of "kom-". This is cosmetic, but it doesn't match the other marketplaces.

**The other apps:**
- **Udaan:** there's no web sign-up for sellers.
- **KiranaPro and Jumbotail:** I couldn't find a public seller sign-up for either.

For these, are you already a seller (like on Kirana Club), or do you have a contact or app login for them?

---

## User

our price should also be updated based on the 25% commission

---

## Assistant

Price will be set to 75% of MRP: ₹187.50 for singles and ₹675 for 4-packs. Starting with Jasmine single to see how the MRP change works.

---

## Assistant

Kirana Club didn't accept the change. A seller can raise the price by at most 5% in one edit (to ₹140.96 here), and anything more has to go through their support team. Nothing was submitted.

---

## Assistant

I couldn't update the Kirana Club prices: their portal blocked the selling price change, so nothing was submitted. On Jasmine single, the portal accepted MRP ₹250, but it rejected the selling price of ₹187.50. Sellers can raise the selling price by at most 5% in one edit, which is ₹140.96 for this product. Anything above that has to go through Kirana Club support. I cancelled the edit, so all 8 products are still at MRP ₹179 (singles) and ₹579 (4-packs).

**Prices you want (25% commission):**

| Product | MRP | Selling price | Highest the portal allows |
|---|---|---|---|
| Singles (×4) | ₹250 | ₹187.50 | ₹140.96 |
| 4-packs (×4) | ₹900 | ₹675.00 | about ₹455.96 |

**Option 1: email Kirana Club support.** I'd draft one email to sellersupport@kirana.club covering all 8 SKUs, asking for MRP ₹250/₹900 and price ₹187.50/₹675. You'd review it before it's sent. It could also ask about the "2 per pack" setting on the singles.

**Option 2: change the MRP now and raise the price 5%.** Each product goes to review with the new MRP and a price of ₹140.96 or ₹455.96. Support would still need to approve the rest of the price increase. Until then, retailers would get about a 44% margin on singles and about 49% on 4-packs, instead of 25%.

**Pack size:** all four singles are still set to "2 per pack". If that's a mistake, fix it in the same change, because changing pack size also creates a new product.

**Udaan, KiranaPro and Jumbotail:** none has a public seller sign-up I could use. Are you already a seller on any of them, or do you have a contact there?

---

## User

I want to be selling the product for 179, but the MRP printed should be 250 how do we do that

---

## Assistant

Change only the MRP and keep the selling price where it is. On Kirana Club that gives you exactly that, and it also avoids the 5% price-increase limit.

**What the two prices mean there:**
- **Selling price (₹134.25 now):** what the kirana shop pays you. Kirana Club's 8% commission comes out of this.
- **MRP:** the printed maximum. The shop can charge its customers anything up to it.
- **"Margin: 25%":** the shop's margin, worked out against the MRP. Right now that's ₹179 − ₹134.25 = ₹44.75, which is 25% of ₹179.

So the shop currently pays ₹134.25 and sells to the shopper at up to ₹179.

**With MRP ₹250 and the selling price unchanged at ₹134.25:**
- The shop still pays ₹134.25, and you still receive the same amount after commission.
- The can shows MRP ₹250, which matches the label, Amazon, Flipkart and Instamart.
- If the shop sells at ₹179, it keeps the same 25% (₹44.75), the same as today.
- The portal will show the margin as about 46%, because it calculates against MRP. It's the same money, just measured against ₹250.

Do the 4-packs the same way: MRP ₹900, with the shop price staying at ₹434.25.

**One limit:** Kirana Club has no field for the price shoppers pay. You can't force shops to sell at ₹179; they can charge anything up to ₹250. Amazon and Flipkart let you set ₹179 yourself, but here the shop decides. To push for ₹179, you'd use a scheme or a note in Kirana Club's retailer campaigns. I wouldn't put "₹179" in the product description, because the reviewers may treat it as a price claim.

**How it would go:**
1. I change the MRP on all 8 products: ₹250 for the singles, ₹900 for the 4-packs. The selling prices stay the same.
2. Kirana Club creates 8 replacement products and sends them for review. The current ones keep selling until each replacement is approved.
3. You'd need to decide about the "2 per pack" setting on the singles before I start, because changing pack size also creates a new product, so it should go in the same edit. Is it right that the singles are sold in twos on Kirana Club, or should it be 1 per pack? If you aren't sure, I'll leave it as it is.

Should I go ahead and change the MRP on all 8 this way?

---

## User

ok go ahead

---

## Assistant

Pack size stays as it is. Starting with Jasmine single, MRP only.

---

## Assistant

Confirmation dialog: "MRP ₹179 → ₹250, makes a new product". Confirming.

---

## Assistant

Mint single is also sent (MRP ₹179 → ₹250, nothing else changed). Doing the remaining six the same way, checking each confirmation dialog shows only the MRP change.

---

## Assistant

Hibiscus & Rose single sent. Next: Ginger single, then the four 4-packs (₹579 → ₹900).

---

## Assistant

The batch script hit the browser's time limit partway through, so I'm checking which products actually went through.

---

## Assistant

All 8 Kirana Club changes are in review: singles at MRP ₹250, 4-packs at ₹900, retailer prices unchanged.

---

## Assistant

All 8 Kirana Club products have gone to review with the new MRP, and no other field was changed. Each confirmation screen showed only "MRP ₹179 → ₹250" or "MRP ₹579 → ₹900".

| Product | MRP | Retailer pays (unchanged) | Status |
|---|---|---|---|
| Jasmine, Mint, Hibiscus & Rose, Ginger singles | ₹250 | ₹134.25 | Under review |
| Jasmine, Mint, Hibiscus & Rose, Ginger 4-packs | ₹900 | ₹434.25 | Under review |

The current listings at ₹179 and ₹579 keep selling until each new one is approved, and then they're delisted. The pack size on the singles is still "2 per pack", as you left it.

**Other B2B apps:** I can't create new seller accounts there for you. Signing up needs a mobile OTP, and the password plus GSTIN, PAN and bank details have to be entered by you. I can open each sign-up page and fill in the product and business details around those steps. Once you're signed in, I can create the listings with the same MRPs and prices. That's how Kirana Club went: you signed in, I did the rest.

These are the B2B apps I know of that sell FMCG to kirana stores:

- **Udaan:** the largest of these. Sign-up is through the udaan app, because the website has no seller sign-up.
- **ApnaKlub:** an FMCG wholesale app for kiranas.
- **Jumbotail:** grocery B2B; seems to need contact with their sales team.
- **Flipkart Wholesale (Best Price):** you already have a Flipkart seller account, which may help here.
- **Metro Cash & Carry and Amazon Business:** both take on suppliers. Amazon Business can use your existing Amazon seller account.
- **ONDC through a seller app such as Mystore:** one listing there reaches KiranaPro and other ONDC buyer apps.

Some of these may not take a new brand without a sales conversation.

---

## User

Udaan and ApnaKlub

---

## Assistant

I couldn't set up either one from a browser. Neither has a web page where a brand can sign up, so there's nothing I can fill in for you on either.

**Udaan:** the "Sell on Udaan" page only describes the program and has no sign-up form ([udaan.com/help/sell-on-udaan](https://udaan.com/help/sell-on-udaan)). Seller sign-up happens in the **udaan app** on your phone: mobile OTP, then GSTIN, PAN and business address. Once you're in, I can't work in the app, but if Udaan gives you a web seller dashboard I can create the listings there. A third-party site lists help@udaan.com as Udaan's support address, but that isn't confirmed by Udaan.

**ApnaKlub:** the website is aimed at retailers, and suppliers get no sign-up page ([apnaklub.com](https://www.apnaklub.com/)). They say they carry "400+ FMCG brands", so they bring brands on by direct contact. The contacts on their site are **info@apnaklub.com** and **+91-8929185355**. Their [App Store listing](https://apps.apple.com/in/app/apnaklub/id1590195613) also mentions becoming a supplier, but it doesn't say how.

**What you can do:**
1. **Udaan:** sign up in the udaan app yourself. It's about 5 minutes with your GSTIN, PAN and bank details. Then tell me if they offer a web dashboard.
2. **ApnaKlub:** email or call them. I can draft the email: SuprGut's four flavours, single cans at MRP ₹250 and 4-packs at ₹900, your Kirana Club retailer prices as a guide, HSN, FSSAI, and shelf life. You'd review it before sending, and I'd only send it through Gmail if you approve. I don't have Gmail connected in this session, so the draft would come to you to send.

The same email approach would work for Udaan if you'd rather not use the app.

---

## User

Yes, draft both

---

## Assistant

I've drafted the supplier enquiry emails for ApnaKlub and Udaan in [B2B_supplier_enquiry_emails.md](B2B_supplier_enquiry_emails.md). Nothing has been sent, because Gmail isn't connected here.

**Before you send:**
- **Your details:** add your name and phone number in both emails.
- **4-pack EANs:** only the Jasmine 4-pack's (8908032012041) is known. Add the others, or say they're available on request.
- **Single-can price:** Kirana Club lists the singles as "2 per pack". If retailers get 2 cans for ₹134.25, change the "₹134.25 per can" line to match.
- **Udaan address:** help@udaan.com comes from third-party sites, not Udaan itself. The more reliable route is to sign up in the Udaan app and use its seller support chat.
- **ApnaKlub phone:** you can also call them on +91-8929185355.

Both drafts list the MRP as ₹250 per can and ₹900 per 4-pack, and make no health or "sugar-free" claims.

Still waiting elsewhere:
- **Instamart Ginger:** the new request is on hold until the old one (under Fermented Tea) is resolved.
- **Kirana Club:** the 8 MRP changes are under review.
- **Flipkart:** the 6 listings are waiting for your go-ahead to send to quality check.

---

## User

get this listed on all other ecommerce and B2B sites as much as possible

---

## Assistant

Checking each platform's seller sign-up page, starting with Blinkit, to see what it asks for before anything is created.

---

## Assistant

Building a master catalogue and platform tracker from the existing Flipkart sheet, so every platform's form can be filled from one place.

---

## Assistant

I've checked which platforms you can sell on and what each needs, but no new seller accounts exist yet. Every sign-up needs an OTP sent to your phone or email and your agreement to that platform's terms, so I need you at the keyboard for each one. Once you've entered the OTP, I can fill in the rest of the forms.

I made one workbook for this, [SuprGut_Marketplace_Rollout.xlsx](SuprGut_Marketplace_Rollout.xlsx), with two sheets:
- **Master Catalogue:** all 8 SKUs with titles, five feature bullets, description, ingredients, EAN, MRP, selling price, HSN, FSSAI, package size and weight, shelf life and retailer price. It's built from the Flipkart sheet, plus the confirmed Mint and Hibiscus & Rose EANs and the two missing 4-packs. Most sign-up forms ask for these same fields.
- **Platform Tracker:** 18 platforms, showing how each suits a chilled product, how you sign up, what they need from you, and where things stand.

**Where I'd start.** Your drinks have to stay at 0–4 °C, so quick-commerce apps fit best because they keep stock chilled in local warehouses:
- **Blinkit:** I looked at the [seller hub](https://seller.blinkit.com) sign-up. It takes an OTP or Google sign-in, then asks for your GST certificate, bank details, FSSAI licence, logo and a digital signature. You also have to add each Blinkit warehouse as an extra place of business on your GST registration.
- **Zepto:** brand onboarding is reportedly at brands.zepto.co.in, but only third-party guides say so; that address didn't load when I tried it. It asks for GST, PAN, bank details, FSSAI, a trademark and your expected monthly volume. Your SuprGut trademark document is in the Flipkart folder.
- **Others that fit:** BigBasket / BB Now, Flipkart Minutes, and selling through ONDC if you deliver yourself in Chennai.

**Easy B2B wins:**
- **Amazon Business:** you turn this on inside your existing Seller Central account.
- **IndiaMART and TradeIndia:** free listings that bring you enquiries; sign-up is a mobile OTP.

**Where I'd hold back:**
- **JioMart, Meesho and plain Flipkart** ship at room temperature, which is risky for an unpasteurized drink.
- **Your labels contradict this:** they say "store in a cool dry place *or* refrigerate". Settle which it is before you list anywhere that ships without refrigeration.

Sources: [Unicommerce: selling on Blinkit](https://unicommerce.com/blog/how-to-sell-on-blinkit-seller-onboarding-guide-2026/), [eChai: Zepto brands portal](https://echai.ventures/d2c/r/zepto-for-brands-partner-onboarding--r-zepto-brands-portal), [Confetti: Zepto onboarding](https://confetti.design/blog/zepto-onboarding-process), [Unicommerce: JioMart registration](https://unicommerce.com/blog/jiomart-seller-registration-how-to-sell-on-jiomart/)

---

## User

if the ecommerce partner doesnt have refrigeration , we can supply it from our warehouse. Go ahead and create it in such a way for those

---

## Assistant

JioMart's seller sign-up opens with its Terms & Conditions. I'm reading them before you decide whether to accept.

---

## Assistant

All three sign-ups are open in Chrome, and each one now needs you. I'm noting the self-ship setup in the tracker.

---

## Assistant

I've set up JioMart, Meesho and IndiaMART to ship from your own warehouse, but no account exists yet. All three sign-ups are open in Chrome, and each is waiting on a step only you can do.

**What each tab needs from you:**
- **JioMart** (identity.seller.jiomart.com): the first screen asks you to tick "I have read and agree to the Terms & Conditions". I couldn't read the terms because the text didn't load, so open them first. The page also says registration must be done by someone authorised to act for the business.
- **Meesho** (supplier.meesho.com): click **Start Selling**, then enter your phone number and the OTP.
- **IndiaMART** (seller.indiamart.com): enter your mobile number and the OTP. I don't have your business phone number; it's still a blank in the email drafts too.

Once you're past those steps, I'll fill in the business and product details from the master catalogue. You'll need your GST and PAN numbers, bank details (you enter the bank account numbers yourself) and the FSSAI licence. On each platform I'll choose "seller fulfilled" or self-ship, never their own warehouse.

**Updated [SuprGut_Marketplace_Rollout.xlsx](SuprGut_Marketplace_Rollout.xlsx):** the tracker now has a Fulfilment column. Flipkart, JioMart, Meesho, IndiaMART, TradeIndia, Amazon Business and the B2B apps are set to ship from your warehouse.

**Two things before the first order:**
- **Packaging:** a chilled can sent by courier needs an insulated box with gel packs. It takes 2–5 days across India, so you may want to limit delivery to nearby pincodes at first.
- **Label:** the "cool dry place or refrigerate" wording still needs settling, since these listings will carry it.

The Zepto and Blinkit sign-ups come after these three; both also need an OTP from you.

---

## User

jiomart i have already done

---

## Assistant

Reopening Meesho and IndiaMART in this new tab group, so all three are ready for you.

---

## Assistant

I can't add anything on JioMart yet because the account is signed out. The Chrome tabs from earlier had closed, so I opened a fresh set, and JioMart showed its login page asking for user ID, password and a captcha. I can't enter passwords or solve captchas, so please sign in on the JioMart tab.

Once you're in, I'll check how far the registration got. If it's approved, I'll add the 8 products from the master catalogue, set to ship from your own warehouse. If it's still waiting on documents, I'll fill in whatever business details are left.

The Meesho and IndiaMART sign-ups are open in the next two tabs. Each still needs your phone number and an OTP.

---

## User

Signed in

---

## Assistant

I can't reach your JioMart sign-in yet. The tab group I was working in had closed again, the second time this has happened, so the JioMart tab you signed into is no longer one I can control. I opened JioMart in a new tab, but it shows the login page: your sign-in didn't carry over. That can happen if you signed in to a different Chrome window or profile.

To fix it:
1. Find the new **"Login in to JioMart"** tab, in the tab group Claude opened.
2. Sign in there, entering the user ID, password and captcha yourself.
3. Leave that tab and its group open. Closing the group, or dragging the tab out of it, cuts off my access.

Nothing has been added on JioMart so far.

---

## User

Signed in there

---

## Assistant

The account is live, with your own warehouse (Suprfoods, 600113) already set as the fulfilment centre. Now I'm looking for the catalogue section.

---

## Assistant

Checking whether the SuprGut brand is already approved on JioMart; products can't be listed until it is.

---

## Assistant

SuprGut is already approved on JioMart under Cold Drinks. Next I'm checking which products already exist.

---

## Assistant

All 4 single cans are already published on JioMart. Now I'm checking their MRP and price in your offerings.

---

## Assistant

All 4 are active. Opening Jasmine to check its MRP and selling price.

---

## Assistant

The edit form won't load. JioMart shows "No valid Fulfiller Branch available for this category", so I'm checking the public JioMart site to see what shoppers see.

---

## Assistant

SuprGut doesn't appear when you search JioMart from a Chennai address. I'm checking stock and fulfilment settings in the seller portal.

---

## Assistant

JioMart wants the FSSAI certificate uploaded again, and that will send the centre back for approval. I'm checking whether you have a current FSSAI certificate file on this PC.

---

## Assistant

Your SuprGut cans are listed on JioMart, but shoppers can't buy them. JioMart marks your warehouse's FSSAI licence as expired, so it has made all your food products unavailable for new orders. That's also why searching "suprgut" on jiomart.com from a Chennai address finds nothing.

**What's already set up on JioMart:**
- **Account:** SUPRFOODS, vendor ID CY6TJI, approved.
- **Brand:** SuprGut, approved under Cold Drinks.
- **Products:** Jasmine, Zesty Ginger, Hibiscus & Rose and Misty Mint single cans are all published and active (codes KOM-JAS, KOM-GIN, KOM-HNR, KOM-MIN).
- **Shipping:** your Taramani warehouse (600113) is already the fulfilment centre, so orders would ship from you.

**What's blocking sales:** on that warehouse's address record, JioMart shows: "FSSAI license has expired. Food products have been made unavailable for fresh orders till the license is renewed." Because of this, I couldn't open the product edit pages to check the MRP is ₹250, or add the 4-packs.

**The fix:** upload a current FSSAI certificate on that warehouse's record. JioMart will then review the record again. The only certificate on this PC, `Downloads\fssai.pdf`, is the wrong one: it belongs to Tattvamasi Organics LLP and expired on 21 June 2025. I need the SuprFoods certificate for licence 12425999000674. If that licence has also lapsed, it has to be renewed on foscos.fssai.gov.in first.

The Platform Tracker sheet in [SuprGut_Marketplace_Rollout.xlsx](SuprGut_Marketplace_Rollout.xlsx) now shows this. Once the licence is accepted, I'll check the MRP on the 4 cans and add the Jasmine and Ginger 4-packs. Mint and Hibiscus & Rose 4-packs need EANs first.

The Meesho and IndiaMART sign-ups still need your phone number and an OTP.

---

## User

D:\Suraj\Personal\Tax_GovtEtc\SuprFoods\Suprfoods- Renewed License copy-2026-27.pdf

---

## Assistant

The update went through and the fulfilment centre now shows as pending review. There's an edit icon next to "FSSAI", which I'm opening to upload the certificate.

---

## Assistant

The self-declaration in Downloads is JioMart's blank template, and it needs your signature, so I can't submit it for you. I'll pre-fill everything except the signature so you only have to sign.

---

## Assistant

I couldn't upload the licence yet. JioMart wants the certificate and a signed self-declaration in the same step, and the declaration needs your signature.

**Licence:** this is the right file. It's licence 12425999000674 for SUPRFOODS at the Taramani premises, covers all four Kom-Cha flavours, and the renewal runs from 1 Dec 2026 to 30 Nov 2027. JioMart has the old expiry of 30 Nov 2026 on file, which is why it treats the licence as expired.

**What I did on JioMart:**
- I re-saved the Taramani warehouse record with "Selling Food Products" ticked. It now shows as pending JioMart review.
- I opened the licence upload box, then cancelled it without saving.

**Declaration for you to sign:** [JioMart_FSSAI_Self_Declaration_SUPRFOODS_TO_SIGN.pdf](JioMart_FSSAI_Self_Declaration_SUPRFOODS_TO_SIGN.pdf) is JioMart's own template with SUPRFOODS, today's date, Chennai, your name and the licence number filled in. Sign in the Signature Panel on page 2 and save it as a PDF.

**Possible snag:** clause (iii) of the declaration says your FSSAI licence must include the "Trade/Retail – Retailer" business type to sell on JioMart. Your licence lists only Manufacturer types. JioMart may reject the update for that reason. If so, you'd add "Trade/Retail – Retailer" on foscos.fssai.gov.in; a similar change cost ₹1,180 earlier this year.

Once the signed copy is saved, I'll upload both files, change the expiry to 30 Nov 2027, and submit.

---

## User

will come to this at the end, proceed with other websites

---

## Assistant

Opened sign-up pages for IndiaMART, Meesho, Blinkit and Zepto. Now finding each one's phone or email field.

---

## Assistant

You're already signed in to IndiaMART, partway through seller registration: it wants at least 3 products. I'm adding all four flavours with their main photos.

---

## Assistant

Photos uploaded. Now typing the product names.

---

## Assistant

Three products are saved. Adding Hibiscus & Rose as the fourth.

---

## Assistant

All 4 flavours are saved with photos. Completing the IndiaMART registration.

---

## Assistant

IndiaMART is done: you're registered as a seller on the free plan, with all 4 flavours, and the catalogue goes live shortly. Now checking Zepto and Meesho.

---

## Assistant

You're already signed in to Zepto's vendor portal, so I'm filling the brand form with your contact and brand details.

---

## Assistant

Blinkit: your SUPRFOODS seller account already exists, with no approved listings. Checking what adding a product involves, since Blinkit's notices mention a ₹25,000 fee per product request.

---

## Assistant

Blinkit's add-product form has 5 steps. I'll fill the first four for Jasmine and stop before anything that involves a fee.

---

## Assistant

Blinkit category is set to Cold Drinks & Juices > Soft Drinks > Cold Drink Cans. Now entering brand, name, barcode and can size for Jasmine.

---

## Assistant

Step 1 is complete for Jasmine. Saving and moving to attributes.

---

## Assistant

Draft saved (request 1047656). The attributes step requires nutrition values, so I'm reading them off the Jasmine nutrition label image.

---

## Assistant

I have the label values: per 100 ml, 28 kcal, 6.8 g total sugar and 5.6 g added sugar. Filling in Blinkit's attribute fields.

---

## Assistant

Description is now 410 characters, under Blinkit's 450 limit. Filling the remaining required fields: nutrition per 100 ml, food type, shelf life and beverage type.

---

## Assistant

Filling the remaining nutrition values, shelf life (90 days), food type and beverage type.

---

## Assistant

Blinkit didn't register the description and manufacturer address. I'm clearing both and retyping them.

---

## Assistant

Blinkit Jasmine has moved on to step 3, Pricing. I'm filling in MRP, HSN and selling price now.

---

## Assistant

Searching for a cold-drinks business category.

---

## Assistant

Meesho has a Grocery › Beverages › Packaged Beverages category, so I'm opening it to see the catalog form.

---

## Assistant

Selecting Cola & Soft Drinks, which matches the soft-drink positioning.

---

## Assistant

All 4 images loaded. Continuing to the product details form.

---

## Assistant

Meesho: the catalog has 4 flavours with front images, and HSN, name, FSSAI and manufacturer are filled. Now doing the price table and dropdowns.

---

## Assistant

Meesho offers only one GST rate for HSN 220299: 40%, the post-Sep-2025 slab for sugar-added beverages. I'll select it here, and it's worth checking with your CA before you file.

---

## Assistant

Still on Meesho: working through the remaining dropdowns (weight, shelf life, quantity, generic name).

---

## Assistant

Setting Meesho shelf life to 3 months, then net quantity and generic name.

---

## Assistant

The Jasmine product on Meesho is filled in. Next I'm adjusting the name, SKU and description for Ginger, Mint and Hibiscus & Rose.

---

## Assistant

The Meesho form had copied the values to product 2 without displaying them, so a few fields got doubled. I'm checking the field values and fixing them.

---

## Assistant

Pricing is saved. Now uploading the Blinkit images.

---

## Assistant

Wrong rotation direction, so I'm flipping it.

---

## Assistant

Uploading the additional images (nutrition, ingredients, veg mark), then saving.

---

## Assistant

The Blinkit Jasmine listing is filled in and waiting at the last step, Verify & Submit. I haven't clicked submit.

**Blinkit Jasmine (request 1047656)**
- **Pricing:** MRP ₹250, selling price ₹179, HSN 22029990, business category Grocery – Drinks.
- **GST:** I set 40% IGST, which Blinkit splits into 20% CGST + 20% SGST. Meesho only offers 40% for this HSN, so it's probably the right slab for a sugar-added drink after the Sep 2025 changes. Please confirm with your CA.
- **Landing price (what you invoice Blinkit):** I entered ₹179 as a placeholder because I don't know your actual trade price. Please give me the real figure.
- **Fees:** Blinkit will charge about ₹88.58 per can plus 18% GST:
  - ₹5 to receive stock
  - ₹30 storage
  - ₹50 per order
  - 2% commission
  - At ₹179, that's roughly half the selling price.
- **Images:**
  - Front: the can.
  - Back: your label artwork.
  - Barcode: a new `images/jas_barcode.jpg`, cut from the label.
  - Extra: nutrition, ingredients and lifestyle shots.
  - Not used: the Jasmine_Expiry_View photo from the Instamart folder, because its label text is garbled.
- **Risks to check before submitting:**
  - Submitting may lead to the ₹25,000 cluster reservation fee.
  - Blinkit wants an FSSAI licence covering Wholesaler/Distributor, and yours is Manufacturer only.
  - Ginger, Mint and Hibiscus & Rose still need to be created; I'll do those after you decide on Jasmine.

**Meesho:** one catalog with all four flavours, front images uploaded, under Grocery › Packaged Beverages › Cola & Soft Drinks. Nothing is submitted.
- **Done:** Jasmine (product 1) is fully filled in:
  - GST 40%, HSN 220299 (Meesho only offers the 6-digit code), price ₹179, MRP ₹250, SKU SG-JAS-250
  - FSSAI, maker details, shelf life 3 months, Veg, 250 ml, description
- **Inventory:** I set 24 units, one case, as a placeholder. Tell me the real stock number.
- **Ginger (product 2):** I fixed the fields that got doubled when the form copied values over. Its dropdowns still need setting.
- **Mint and Hibiscus & Rose (products 3–4):** most fields still to fill.
- **Warnings:**
  - Meesho's couriers take 3–7 days with no cold chain, which is risky for an unrefrigerated, unpasteurized drink.
  - Meesho also shows "E-signature missing", which you'll need to add before it can invoice on your behalf.

**Zepto:** still needs your annual turnover, online turnover, website URL, and whether you serve Pan India or specific cities.

---

## User

Yes, submit Jasmine

---

## Assistant

Filling in the basic details for the Blinkit Ginger request: brand, name, EAN and unit.

---

## Assistant

Ginger is draft 1047661. I'm reading the Ginger label for its nutrition values and ingredients.

---

## Assistant

Filling the remaining Blinkit Ginger attributes: nutrition, ingredients, a shorter description, origin and care details.

---

## Assistant

Ginger's ingredients text ended up in the Unsaturated Fat field. Clearing it and checking the Ingredients field.

---

## Assistant

Saving to let Blinkit's validation flag anything missing.

---

## Assistant

Fixing a few size fields that Blinkit didn't register for the Ginger draft. Saving again now.

---

## Assistant

Most Ginger fields now register with Blinkit. Nutrition and ingredients are still flagged, so I'm testing whether Blinkit rejects the text itself.

---

## Assistant

Blinkit's Ginger form has stopped registering edits to two fields, so I'm reloading the draft and filling them again.

---

## Assistant

Re-entering the Ginger attributes on Blinkit by clicking fields on screen, because its field references kept jumping to the wrong inputs.

---

## Assistant

Still on the Blinkit Ginger attributes. Next are shelf life, food type and beverage type.

---

## Assistant

Now selecting Soft Drink, then filling the marketer, country, packaging and care fields higher up.

---

## Assistant

Now country (India) and packaging (Can).

---

## Assistant

The X-and-retype approach worked for ingredients. Applying it to energy, then fixing the size fields at the top.

---

## Assistant

Blinkit isn't registering single-digit entries, so I'm entering the dimensions as 6.0.

---

## Assistant

Only length is left. Retyping it.

---

## Assistant

Ginger attributes are saved. Now on pricing.

---

## Assistant

Pricing is saved, and I'm now on images. I'm making barcode images for Ginger, Mint and Hibiscus & Rose from their labels.

---

## Assistant

Blinkit Ginger (draft 1047661) is at Verify & Submit. I'm holding it so I can ask you about all three together. Starting Mint: reading its label first.

---

## Assistant

Starting the Blinkit Misty Mint draft now, filling in category, brand, name and UPC.

---

## Assistant

Category set. Now the brand field.

---

## Assistant

Basic details look right. Saving and moving to attributes.

---

## Assistant

The Mint form's layout keeps moving while I type, so I'm switching to filling the fields directly by their labels.

---

## Assistant

Most text fields are filled. Next are the dropdowns: packaging type, country, food type and beverage type.

---

## Assistant

That fixed it: typing a real keystroke into a field clears its "required" error. I'll do the rest one at a time, because the layout shifts each time an error clears.

---

## Assistant

Now FSSAI and manufacturer (same row), then marketer.

---

## Assistant

Now the packaging type dropdown.

---

## Assistant

Your usage limit was reached, so I've stopped partway through the Blinkit Misty Mint request. Nothing has been submitted or paid for anything new.

**Done:**
- **Jasmine:** submitted on Blinkit as you approved. It's request 1047656, at number 4189 in the review queue.
- **Ginger (1047661):** fully filled and saved as a draft. The Blinkit request list now shows a "Pay & Submit" button for it, where Jasmine went straight into the queue. Submitting it may now mean paying the ₹25,000 cluster fee, so I won't click it without your go-ahead.
- **Mint (1047663):** started, with the basic details and most of the attributes page filled in:
  - Product details: category, brand, name, UPC 8908032012027, unit 1 × 250 ml.
  - Packaging: dimensions, weights, case sizes, packaging type Can, country India.
  - Label text: nutrition, ingredients (ending "Dried Mint Leaves"), description, the manufacturer and marketer addresses, storage, customer care, key features, allergen note, and the sugar and energy values.

**Left to do:**
- **Mint:**
  - The FSSAI field still says "required" even though the number is in it; I need to clear and retype it.
  - Food type, shelf life and beverage type are still empty.
  - I haven't checked that the height and weight fields were saved properly.
  - Pricing and images are still to do, then stop at Verify & Submit.
- **Hibiscus & Rose:** the same steps as Mint, with the ingredients ending "Dried Hibiscus & Rose".
- **Ginger, Mint and Hibiscus & Rose:** I'll ask you once before submitting any of them.
- **Meesho:** finish products 2–4 and save. You also need to add the e-signature on the account.
- **Tracker:** update the spreadsheet, then carry on with Zepto, the other platforms, and JioMart at the end.

---

## User

Yes, continue

---

## Assistant

You've hit your 5-hour limit · resets 12:30am (Asia/Kolkata)

---

## User

I hit my usage limit while you were working, but it has reset now. Please continue from where you left off.

---

## Assistant

FSSAI error is cleared. Now giving the other auto-filled fields a real keystroke so the form saves them.

---

## Assistant

Length and height still show "required". Retyping them now.

---

## Assistant

Now selecting Soft Drink, then fixing the sugar and energy fields at the top of this section.

---

## Assistant

All errors are cleared. Nudging added sugar, then saving.

---

## Assistant

Attributes saved. Now pricing: MRP first.

---

## Assistant

Now IGST, selling price and landing price.

---

## Assistant

Mint pricing is in (MRP ₹250, price ₹179, 40% IGST). Now setting its business category.

---

## Assistant

Grocery - Drinks is set. Saving pricing and moving to images.

---

## Assistant

Uploading the Mint images: front, back label, extras, barcode and packed shot.

---

## Assistant

All Mint images uploaded, and the barcode is upright. Saving to Verify & Submit.

---

## Assistant

Mint is at Verify & Submit. Checking that the attribute values saved before moving on.

---

## Assistant

Storage tips, key features, customer care and the manufacturing licence didn't save. Going back to edit those four.

---

## Assistant

Filling them by real typing, bottom to top so the layout shifts don't move my targets.

---

## Assistant

All four are in. Saving back through to Verify & Submit.

---

## Assistant

Storage tips, care details and key features still didn't save. Trying once more, clicking away after each field.

---

## Assistant

Mint (1047663) is at Verify & Submit. Starting Hibiscus & Rose now.

---

## Assistant

Same sequence as Mint for the basic details.

---

## Assistant

Hibiscus & Rose draft is 1047699. Filling the attributes from the bottom up.

---

## Assistant

The number fields show the same stale "required" errors as before. Retyping them one at a time, bottom first.

---

## Assistant

Top section is clean. Scrolling to the Info section.

---

## Assistant

No errors left in this block. Now packaging type and country.

---

## Assistant

Now selecting Can, then moving to the nutrition fields below.

---

## Assistant

All attributes are filled with no errors. Saving and going to pricing.

---

## Assistant

Pricing is done. Saving and uploading the Hibiscus & Rose images.

---

## Assistant

Hibiscus & Rose reached Verify & Submit, but the optional fields dropped on the first save, the same as with Mint. Doing the edit pass for them.

---

## Assistant

I've confirmed from a fresh reload that the optional fields didn't save on Hibiscus & Rose; only the manufacturing licence stuck. I'm filling them again on the reloaded page.

---

## Assistant

Care, key features and allergen have saved now. Storage tips still hasn't, so I'm retrying that one on its own.

---

## Assistant

All the optional fields on Hibiscus & Rose have saved now. Clicking through to its Verify & Submit page.

---

## Assistant

Hibiscus & Rose is at Verify & Submit. Now checking which optional fields stuck on Mint and Ginger.

---

## Assistant

Mint is only missing customer care; Ginger is missing licence, storage, care and allergen. Adding Mint's care line now.

---

## Assistant

Blinkit won't keep the customer-care line on Mint, even after a reload and retype. That field is optional, so I'm leaving it. All three drafts are saved. Moving to the Meesho catalog.

---

## Assistant

Meesho wants the returns price below the ₹179 selling price, so I'm setting it to ₹178. Then I'll fill the Ginger dropdowns.

---

## Assistant

Filling the Meesho Ginger product's dropdowns: shelf life now, then net quantity, veg and weight.

---

## Assistant

Picking 250ml as the weight for the Meesho Ginger product. After that, I'll check the whole form for errors.

---

## Assistant

The Ginger product shows no errors. Scrolling up to see the product list and to fix Jasmine's returns price too.

---

## Assistant

Products 3 and 4 already exist with their images. Checking Product 1's returns price first.

---

## Assistant

Product 1's Meesho price is blank, so I'm filling it with 179 and setting the returns price to 178.

---

## Assistant

Product 1 is fixed. Opening Product 3 (Mint) to see what's filled.

---

## Assistant

Product 3 still carries Jasmine's name and description, so I'm rewriting it for Mint.

---

## Assistant

Returns price got auto-filled (163) before I typed; fixing it, then scrolling right for SKU.

---

## Assistant

Typing didn't go into the search box. I'll click it directly.

---

## Assistant

Shelf life set. Scrolling the page down a bit to give the dropdowns room.

---

## Assistant

Now Veg/NonVeg at (565,524).

---

## Assistant

Product 3 (Mint) on Meesho is nearly done. Prices, SKU, FSSAI and the dropdowns are set, and I'm replacing the Jasmine description now.

---

## Assistant

Product 3 is complete. Moving on to Product 4 (Hibiscus & Rose).

---

## Assistant

Now FSSAI and generic name.

---

## Assistant

Same layout as Product 3, so I'll repeat those steps: pick the generic name, scroll, then fill the dropdowns.

---

## Assistant

Net Quantity didn't open; clicking it again.

---

## Assistant

Product 4's dropdowns are filled. Next I'm setting its packer details and description.

---

## Assistant

All four Meesho products are filled in. Saving the catalog as a draft; it won't be submitted.

---

## Assistant

The Meesho draft saved with 4 products. Next I'm updating the rollout tracker.

---

## Assistant

The Meesho catalog is filled in and saved as a draft, but not submitted. Three Blinkit products are ready but also not submitted; that's waiting on your answer in the box below.

**Meesho:** the draft has all four cans: Jasmine, Ginger, Mint and Hibiscus & Rose.
- Each is priced at ₹179 (MRP ₹250), with the same FSSAI number, Veg, 250 ml, 3-month shelf life and SuprFoods as packer.
- Mint and Hibiscus & Rose now have their own names, SKUs (SG-MNT-250, SG-HNR-250) and descriptions. Before this they still showed Jasmine's.
- Meesho needs your e-signature on the account before the catalog can be submitted. Use the "Add Signature" button at the top of the supplier panel.

**Blinkit:** Jasmine is already submitted. Ginger, Mint and Hibiscus & Rose are complete and waiting at Verify & Submit.
- Blinkit's list shows "Pay & Submit" for them, which may mean the ₹25,000 fee. I won't pay it without your yes.
- Mint's customer-care field wouldn't save, and Ginger is missing a few optional details.
- The landing price is a placeholder I entered, so please check it.
- Blinkit may also want an FSSAI Wholesaler/Distributor licence.

**Tracker:** the Blinkit and Meesho rows in [SuprGut_Marketplace_Rollout.xlsx](SuprGut_Marketplace_Rollout.xlsx) now show these statuses.

**Still to do:**
- Zepto needs your turnover, website and coverage answers.
- Not started yet: BigBasket, Flipkart Minutes, ONDC, TradeIndia, Amazon Business, Jumbotail and Metro.
- The Udaan and ApnaKlub emails are drafted but not sent.
- Flipkart drafts are waiting for your QC.
- The JioMart FSSAI upload is still blocked; we kept it for the end.

---

## User

Hold Blinkit for now

---

## Assistant

Blinkit is on hold. The three drafts (Ginger, Mint, Hibiscus & Rose) are saved but not submitted, so no fee has been paid, and the tracker now marks Blinkit as on hold.

Every platform left needs something from you before I can do much:

- **Amazon Business:** this is just a setting in your existing Seller Central account, so it's the quickest. You sign in and I set up business pricing.
- **Zepto:** the sign-up form is already open. It needs your annual turnover, website, and the cities you can deliver to.
- **TradeIndia, ONDC (Mystore) and Flipkart Minutes:** each needs your mobile number or Flipkart sign-in, plus an OTP that you enter.
- **BigBasket, Jumbotail and Metro:** these are vendor enquiry forms. I can fill them in with SuprFoods' contact details once you say yes.
- **Meesho:** add your e-signature (the "Add Signature" button at the top of the supplier panel) before the catalog can be submitted.

---

## User

Amazon Business

---

## Assistant

You're already signed in to Seller Central as SuprGut. Loading the B2B registration page.

---

## Assistant

The B2B menu is already turned on for your account. Opening B2B Central.

---

## Assistant

Amazon Business is already on for your account. Business prices are set per SKU, so I'm checking your live Amazon listings first.

---

## Assistant

Setting tiered business pricing, starting with Zesty Ginger.

---

## Assistant

Business tiers are on the full listing editor, so I'm opening Ginger's offer page.

---

## Assistant

Amazon's listing editor doesn't show business price or quantity-tier fields. I'm turning on the B2B columns in your inventory view preferences instead.

---

## Assistant

Those preferences don't include any B2B columns. I'll set Ginger's business price in the quick panel instead and see whether quantity tiers appear after that.

---

## Assistant

The Quantity Discounts section appeared. Adding the tiers: 6+ at 5% off, 12+ at 10% off, 24+ at 15% off.

---

## Assistant

The layout moved up when the banner closed. Clicking "Add more thresholds" at its new spot.

---

## Assistant

Ginger's first two tiers are in. I'm adding the 24+ case tier and then saving.

---

## Assistant

Ginger single is done: ₹179 business price with tiers at ₹170, ₹161 and ₹152. Now expanding the variation families to reach the other listings.

---

## Assistant

The Jasmine 4-pack business price is saved at ₹579. Adding its three quantity tiers now.

---

## Assistant

Saved. Seven more listings need it. Reading their SKUs and current prices first.

---

## Assistant

Four active listings are left: Hibiscus & Rose, Mint and Jasmine singles at ₹179, and the Jasmine 4-pack at ₹579. Starting with Hibiscus & Rose.

---

## Assistant

Hibiscus & Rose tiers are correct. Saving it, then moving on to Mint single.

---

## Assistant

Same layout, so I'll run the full sequence for Mint in one go.

---

## Assistant

Jasmine single uses the shorter, one-line panel layout like Ginger did.

---

## Assistant

Jasmine single tiers look right. Saving, then doing the Jasmine 4-pack (kom-jas-4p, ₹579).

---

## Assistant

Two-line layout. Running the full sequence at ₹579.

---

## Assistant

The three out-of-stock FBA 4-packs (Ginger, Hibiscus & Rose, Mint) have no consumer price on Amazon at all, so there's nothing to match a business price to. I'm leaving those alone.

---

## Assistant

Amazon Business is live: six of your Amazon offers now have business pricing with quantity discounts. B2B was already turned on in your Seller Central account, so only the pricing needed setting. Amazon says the change takes about 15 minutes to show.

| SKU | Business price | 6+ units (5% off) | 12+ units (10% off) | 24+ units (15% off) |
|---|---|---|---|---|
| kom-gin-1p, kom-hnr-1p, kom-min-1p, kom-jas-1p | ₹179 | ₹170.05 | ₹161.10 | ₹152.15 |
| kom-jas-4p, fba-kom-jas-4p | ₹579 | ₹550.05 | ₹521.10 | ₹492.15 |

**Skipped:** the Ginger, Hibiscus & Rose and Mint 4-packs (kom-gin-4p, kom-hnr-4p, kom-min-4p). They're FBA listings that are out of stock and have no regular price set. Once you price and restock them, I can add the same tiers.

**Something to check:** Ginger's Amazon listing has its MRP set to ₹179, not ₹250. I didn't change it. The other listings may be the same.

The tracker's Amazon Business row now lists all of this.

---

## User

Zepto

---

## Assistant

You chose ranges, but Zepto's turnover fields take exact amounts, so I'll ask for those at the end. First I'm finding your Amazon brand store link.

---

## Assistant

Found the store link. Filling in the website and Pan India now.

---

## Assistant

The Zepto form is filled in except for the two turnover amounts, and nothing has been submitted.

**What's on the form now:**
- **Website:** your Amazon brand store, `amazon.in/stores/SuprGut/…`
- **Coverage:** Pan India.
- **Price range:** ₹179 to ₹579.
- **Online presence:** Amazon, plus JioMart, Kirana Club and IndiaMART under Others. I left Flipkart, Instamart and Blinkit unticked because you aren't live on them yet.
- **Catalogue:** SuprGut_Product_Catalogue.xlsx is uploaded.

**What I need from you:** the exact rupee amounts for the two fields:
- **Annual turnover:** you said under ₹10 lakh. Something like "6,50,000" is what the field expects.
- **Online turnover:** you said under ₹5 lakh.

I didn't want to put a made-up figure on a vendor application. Once you send both, I'll enter them and check with you before pressing Submit.

**Pan India is a risk:** Zepto may route orders anywhere in the country. A 3-month chilled drink shipped from Chennai would be out of refrigeration for days on long routes. If you'd rather start with Chennai only, tell me with the numbers and I'll switch it.

---

## User

hold on for zepto for now, update meesho, bigbassket and others

---

## Assistant

Meesho's 4-can catalog is still a draft and the e-signature is still missing. I'll come back to it. Now looking for BigBasket's supplier sign-up page.

---

## Assistant

BigBasket's partner sign-up redirected to another domain. Checking where it went.

---

## Assistant

BigBasket's own "Sign Up" link points to its vendor-onboarding site, bbvendorconnect.saturam.com. Opening that.

---

## Assistant

BigBasket's vendor sign-up site (bbvendorconnect.saturam.com) isn't loading; the browser shows an error page. Moving on to TradeIndia, which has a free self-serve listing.

---

## Assistant

TradeIndia's sign-up form is open. I'll fill in the business details but won't press "Continue to Sign Up" until you say so.

---

## Assistant

Zepto is on hold. On the others, Meesho still needs your e-signature, BigBasket's sign-up site is down, and TradeIndia already has a SuprFoods account, so it just needs you to sign in.

- **Zepto:** on hold. The form is saved in its tab, missing only the turnover amounts, and the tracker records that.
- **Meesho:** the 4-can catalog is still a draft, and the e-signature is still missing. That signature is yours to add: use "Add Signature" at the top of the supplier panel. Once it's in, I can submit the catalog when you give the go-ahead.
- **BigBasket:** the "Sign Up" link on its partner page goes to its vendor-onboarding site, bbvendorconnect.saturam.com. That site showed only an error page today. It's worth retrying later, choosing "Brand Owner" as the partner type.
- **TradeIndia:** when I started the sign-up, it said both suprfoods.india@gmail.com and 7550071102 are already registered. Nothing was submitted. Sign in on that tab and I'll add the four cans.
- **Jumbotail:** they take brand enquiries by email. I've added a draft for mission@jumbotail.com to [B2B_supplier_enquiry_emails.md](../instamart_upload/B2B_supplier_enquiry_emails.md), next to the Udaan and ApnaKlub drafts. Nothing has been sent.
- **Metro Cash & Carry:** Reliance Retail now owns it, and I found no public supplier sign-up. The likely routes are a Metro store's buying team or your existing JioMart (Reliance) connection.

Still left: ONDC and Flipkart Minutes need your mobile OTP or Flipkart sign-in. The Udaan, ApnaKlub and Jumbotail emails are ready for you to send.

Sources:
- [bigbasket Partner Login](https://www.bigbasket.com/partner/login/)
- [Jumbotail news room](https://jumbotail.com/news-room/)
- [Reliance Retail acquires Metro Cash & Carry](https://entrepreneur.com/en-in/news-and-trends/reliance-retail-acquires-metro-cash-carry/441630)
- [Unicommerce: how to sell on bigbasket](https://unicommerce.com/blog/how-to-sell-on-bigbasket-seller-registration-guide/)

---

## User

Skip TradeIndia

---

## Assistant

I've marked TradeIndia as skipped in the tracker and noted that a SuprFoods account already exists there if you want it later. I tried to close the TradeIndia tab, but it had moved out of my tab group, so it's still open in your browser.

Two platforms are left that I can start:
- **ONDC (via Mystore):** a seller-app sign-up that will need your mobile OTP. It reaches buyers on Paytm, Magicpin and other ONDC apps, and suits Chennai self-delivery.
- **Flipkart Minutes:** this goes through your existing Flipkart seller account, so you'd need to sign in to Flipkart Seller Hub.

---

## User

ONDC (Mystore)

---

## Assistant

Mystore's seller sign-up starts with a mobile number and an OTP. I'm entering the SuprFoods business number, 7550071102, so the code will go to that phone.

---

## Assistant

The form needs an OTP, an email and a password. I'll add the email and send the OTP. The password and OTP are for you to enter.

---

## Assistant

Mystore sent a 4-digit OTP to 7550071102, and the sign-up form is waiting for you in the Mystore tab in Chrome. I've filled in the phone number and suprfoods.india@gmail.com.

To finish creating the account:
1. Type the 4-digit code into the boxes under the phone number.
2. Choose a password of at least 8 characters.
3. Press **Create account**.

After that I'll fill in the store details: GST, PAN, the Taramani address, the four cans, and delivery limited to Chennai so the drinks stay cold. Mystore will ask for your GSTIN and bank details during setup, and you'll need to type the bank account number yourself.

---

## User

Account created

---

## Assistant

You're in the Mystore dashboard. I'll start with the pickup address (the Taramani warehouse), then look at what ONDC KYC asks for.

---

## Assistant

That click landed on the billing page instead; you're on the free plan, which is fine. Going to the ONDC section now.

---

## Assistant

KYC needs your GSTIN, Udyam number and certificate, and a store logo. Checking whether any of those are already in your project files.

---

## Assistant

The SuprFoods documents folder has the GST certificate. Reading the GSTIN from it.

---

## Assistant

Found what KYC needs: GSTIN 33AFPFS6425R1Z4 and Udyam UDYAM-TN-02-0391283, plus the Udyam certificate PDF and the SuprGut logo. Entering them now.

---

## Assistant

The logo is uploaded. Entering the GSTIN and Udyam number now.

---

## Assistant

The GSTIN checksum is valid, so I'll check what the field actually holds.

---

## Assistant

The value is correct, so the "Invalid GSTIN" came from Mystore's server check. I'll look at the verify response.

---

## Assistant

Tracking is on now. I'll click Verify again and capture the request.

---

## Assistant

I'll fill in the Udyam number while the GSTIN question is open.

---

## Assistant

Mystore ONDC is stuck on step 1 (business details) because Mystore rejects your GSTIN.

**What's filled in:**
- "GST registered" is selected.
- The store logo is uploaded.
- GSTIN 33AFPFS6425R1Z4 is entered.
- Udyam UDYAM-TN-02-0391283 is entered.

**The GSTIN problem:** When I click Verify, Mystore shows "Invalid GSTIN" and its server returns error 406. The number itself is fine: it's typed correctly, 15 of 15 characters, and its check digit is valid. So the refusal comes from Mystore's lookup, not from a typo. The most likely causes:
1. On the GST portal, the GSTIN isn't showing as "Active", for example because it is suspended or returns haven't been filed.
2. Mystore's GST lookup is down or rate-limited at the moment.
3. Mystore won't verify a partnership firm's GSTIN under a seller account registered to a different name or PAN.

**What you can do:**
- **Check the status yourself:** go to gst.gov.in → Search Taxpayer → Search by GSTIN. It needs a CAPTCHA, so I can't do it. If it shows "Active", the fault is on Mystore's side.
- **Write to Mystore support** at reachus@mystore.in about the 406 error. I can draft the email.
- **Don't pick "Not GST registered"** to get past this. The firm is GST-registered, so that would misstate it.

**Still needed from you on this step:** upload the Udyam certificate. Click **Choose File** next to "Udyam certificate" and pick `D:\Suraj\Personal\Tax_GovtEtc\SuprFoods\Udyam_MSME_Cert.pdf`. My upload tool can't read the D: drive.

Once both are sorted, I'll continue with the Taramani pickup address. I'll stop at bank details for you to enter, and I'll ask before the final submit.

---

## User

I'll check GST status

---

## Assistant

Sure. To check it:

1. Go to **gst.gov.in** → **Search Taxpayer** → **Search by GSTIN/UIN**.
2. Enter **33AFPFS6425R1Z4** and the CAPTCHA, then click Search.
3. Note the **GSTIN/UIN Status** and the **Legal Name of Business**.

What to do with the result:
- **If it says "Active" and the legal name is SUPRFOODS:** the problem is on Mystore's side. I'll draft a short email to reachus@mystore.in about the 406 error, and we can press Verify again later in case their lookup was just down.
- **If it says "Suspended" or "Cancelled":** fix that with the GST department first. The same problem may also hit Amazon, JioMart and Blinkit, which use the same GSTIN.

While you're in the Mystore tab, you can also upload the Udyam certificate with **Choose File**. Tell me what the status shows and I'll take it from there.

---

## User

wait until 9:30 AM IST to retry. The gst site was down for maintenance.

---

## Assistant

I've set a one-time retry for **9:30 AM IST today, 1 Dec**. It's about 6:25 AM IST now, so that's roughly 3 hours away.

At 9:30 I'll:
1. Check that the GSTIN and Udyam number are still filled in on the Mystore tab, and re-enter them if they've been cleared.
2. Press **Verify** again.
3. Tell you the result:
   - If it passes, I'll remind you to upload the Udyam certificate, then go on to the pickup address.
   - If it still fails, I'll offer to draft the email to Mystore support.

The retry only runs if this Claude session is still open then. If you close it, just tell me "retry GST" when you're back. Nothing gets submitted along the way.

---

## User

I have uploaded the cert already

---

## Assistant

I can see the Udyam certificate on the Mystore form; it now shows "View uploaded file". Step 1 is complete except the GSTIN check.

Nothing else can move until the GSTIN verifies, because Continue won't go through while it shows "Invalid GSTIN". At 9:30 AM IST I'll press Verify again. If it passes, I'll fill in the Taramani pickup address and stop at bank details for you to enter. If it still fails, I'll draft the email to Mystore support.

---

## Assistant

Both fields are still filled in. Pressing Verify now.

---

## Assistant

Step 2 is open, but the pickup address is prefilled with a Park Town address (600003), not Taramani. I'll search for the Taramani location to set the map pin.

---

## Assistant

The map pin is now in Taramani, but the PIN still shows 600003 and the street fields are generic. Correcting them to the warehouse address.

---

## Assistant

Address fields now read 75/39, Pillayar Koil Street, Kanagam, Taramani, Chennai 600113, Tamil Nadu. Saving and moving on to bank details.

---

## Assistant

Mystore accepted the GSTIN on the 9:30 retry. Steps 1 and 2 of the ONDC form are saved, and it's waiting on your bank details.

- **Step 1, Business details:** done. The GSTIN shows "GSTIN verified". Mystore filled in the business name as **SUPRFOODS** from the GST portal. The Udyam number, your Udyam certificate and the logo are all attached.
- **Step 2, Pickup address:** done. Mystore had prefilled an old Park Town address (600003). I changed it to **SUPRFOODS, 75/39, Pillayar Koil Street, Kanagam, Taramani, Chennai, Tamil Nadu 600113** and saved it.
- **Step 3, Bank details:** for you to fill in, in the Mystore tab:
  1. Type the account number and click **Verify**. Mystore sends a small test deposit (₹1, say) to check it.
  2. Enter the IFSC code.
  3. The account holder name must match SUPRFOODS. If it doesn't, Mystore will ask for the cancelled cheque, which is in your SuprFoods folder.
- **Step 4, Terms & review:** once you're past bank details, I'll show you what's on that page. Nothing gets submitted without your yes.

---

## User

reopen the mystore portal and I will put in my creds. Also, check flipkart and ensure it is all completed

---

## Assistant

The Mystore login page is open. Opening Flipkart Seller Hub in a second tab.

---

## Assistant

Both sites are signed out, so I'll stop here for you to log in.

---

## Assistant

Mystore and Flipkart Seller Hub are both signed out. I've opened each on its login page in a new Chrome tab group:

- **Mystore:** log in with your phone OTP, email or Google. The ONDC form should reopen at step 3, Bank details. Enter the account number, click Verify, then add the IFSC code.
- **Flipkart Seller Hub:** click **Login** at the top right and sign in. I'll then go through Listings Management and check:
  - QC status on the drafts
  - prices against MRP
  - FSSAI details
  - stock
  - shipping and pickup settings
  - whether the Flipkart Minutes route is open

Once you're in, I'll fix anything incomplete on Flipkart and ask before submitting anything. On Mystore I'll take you through the Terms & review page before the final submit.

---

## User

Logged in to both

---

## Assistant

Flipkart shows **0 active, 1 blocked, 1 archived** listings. Opening the blocked one and the in-progress drafts.

---

## Assistant

I'll check how the Flipkart drafts were tracked earlier in this session.

---

## Assistant

The failed pair is Jasmine single (kom-jas-1p) and Jasmine 4-pack (kom-jas-4p). Opening the Jasmine single's errors.

---

## Assistant

Before going further, I'll check what the earlier part of this session found about the Jasmine QC failure.

---

## Assistant

While that search runs, I'll open the Jasmine listing form to read the errors directly.

---

## Assistant

Mystore now says "You are live on the ONDC network". Reading the details.

---

## Assistant

Mystore ONDC is active. Updating the tracker's ONDC and Flipkart rows.

---

## Assistant

Mystore is now live on ONDC, but Flipkart is not complete: nothing is live there yet.

**Mystore / ONDC: active, with no products yet**
- Mystore confirms "You are live on the ONDC network". The registered details are GSTIN 33AFPFS6425R1Z4, SUPRFOODS, the Udyam number, and the IDFC account ending 1021, which shows as verified.
- The catalogue is still empty, so buyers can't find anything yet. The next step is to add the 4 single cans and the 4-packs at ₹179 / MRP ₹250 and limit delivery to Chennai. I can do that next.

**Flipkart: 0 live listings**

The main blocker is that **brand approval for SuprGut was never applied for.** The request (ID 670011468, Drinks & Juices) is still a Draft, so listings under the brand can't pass QC. On that form I've entered FSSAI licence number 12425999000674.

To finish it, click **Upload** on the open Flipkart tab and choose `D:\Suraj\Personal\Tax_GovtEtc\SuprFoods\FSSAI\SUPRFOODS FSSAI CERTIFICATE.pdf`. My upload tool can't read the D: drive. Then I'll click Apply.

Where each listing stands:

| Listing | Status | What's needed after brand approval |
|---|---|---|
| Jasmine single and 4-pack (kom-jas-1p, kom-jas-4p) | QC Failed – Critical | Fix the errors and resend for QC |
| Ginger single, Hibiscus & Rose single, Mint single, Ginger 4-pack | Draft, never sent for QC | Finish and send for QC |
| Hibiscus & Rose and Mint 4-packs | Not created | Create them |
| KO001 | QC failed | Old attempt in the energy-drink category; leave it |
| Bottle (B09) and data cable (hh4) | Archived | Not SuprGut products; I left them alone |

I've updated the ONDC and Flipkart rows in `SuprGut_Marketplace_Rollout.xlsx`.

---

## User

all the files are available in folder D:\Suraj\Personal\Tax_GovtEtc\SuprFoods, use it to upload whatever is required

---

## Assistant

The old FSSAI certificate expired on 30 Nov 2026. The renewed licence (same number, valid to 30 Nov 2027) is the one to upload, so I'll use that.

---

## Assistant

Certificate attached and FSSAI number entered. Adding the brand logo (optional) too, then applying.

---

## Assistant

The FSSAI field picked up a stray "a" at the start. Fixing it.

---

## Assistant

The FSSAI number is now correct. Adding the Jasmine label as the sample MRP-tag image (it shows the brand, the FSSAI number and the MRP block), then clicking Apply.

---

## Assistant

The Flipkart brand-approval form is filled in, but not applied for yet. When I clicked **Apply**, the permission check stopped it: it treats that as a submission, so it needs your clear go-ahead first.

**What's on the form now** (request 670011468, SuprGut, Drinks & Juices):
- **FSSAI certificate:** the renewed licence (`Suprfoods- Renewed License copy-2026-27.pdf`), valid to **30 Nov 2027**. The certificate in the FSSAI folder expired on 30 Nov 2026, so that one would likely have been rejected.
- **FSSAI number:** 12425999000674. A stray "a" crept into the field at the start; I removed it.
- **Brand logo** (optional): the SuprGut logo.
- **Sample MRP-tag image** (optional): the Jasmine Bliss label, which shows the brand, the FSSAI number and the MRP block.

**About the file copies:** the upload tool can't read the D: drive, so I copied the documents Flipkart and the other portals might ask for into `marketplace_rollout\upload_docs\`:
- the FSSAI certificate and the renewed licence
- the GST and Udyam certificates
- the small PAN copy
- the small cancelled-cheque copy
- the trademark e-register

These are sensitive documents now sitting in the working folder, so delete that folder once the uploads are done.

**After the brand is approved,** I'll fix the errors on the Jasmine single and 4-pack and resend them for QC. Then I'll finish and send the Ginger, Hibiscus & Rose and Mint singles and the Ginger 4-pack. I'll also check whether the Hibiscus & Rose and Mint 4-packs still need creating.

You can also click **Apply** yourself at the bottom left of the Flipkart tab.

---

## User

Yes, apply

---

## Assistant

Flipkart showed "Something went wrong" and is redirecting. Checking whether the application went through.

---

## Assistant

The application went through: Flipkart now shows "Approval for selling in this vertical is pending". Updating the tracker.

---

## Assistant

The Flipkart brand approval is submitted and now waiting on Flipkart's review. After I clicked Apply, Flipkart showed a "Something went wrong" message and an endless redirect. Even so, Drinks & Juices now says **"Approval for selling in this vertical is pending"**, so the application went through.

**What happens next on Flipkart:**
- Flipkart usually reviews brand approvals within a few working days. Seller Hub will notify you, and the Drinks & Juices category will become selectable.
- Once it's approved, I'll:
  1. fix the QC errors on the Jasmine single and 4-pack and resend them;
  2. send the Ginger, Hibiscus & Rose and Mint singles and the Ginger 4-pack for QC;
  3. create the Hibiscus & Rose and Mint 4-packs.
- None of the SuprGut listings can go live before approval.

**Other notes:**
- **Expired FSSAI certificate:** the one in your FSSAI folder ran out on 30 Nov 2026. Amazon, JioMart, Blinkit and Meesho may still hold that copy, so they could flag it. Replace it with the renewed licence wherever it was uploaded.
- **Copied documents:** `marketplace_rollout\upload_docs\` holds copies of your GST, PAN, Udyam and FSSAI documents and the cancelled cheque. Delete it once the uploads are done.
- **Tracker:** the Flipkart row in `SuprGut_Marketplace_Rollout.xlsx` now reads "approval pending".

---

## User

Yes, add to Mystore

---

## Assistant

Mystore has logged you out again. While you sign in, I'll pull the product details from the catalogue file.

---

## Assistant

Mystore has logged you out again, so nothing has been added yet. Please **sign in on the Mystore tab** in Chrome. Once you're in, I'll start adding the products.

I'll use the details in `SuprGut_Product_Catalogue.xlsx` for each product:
- title, description and key features
- EAN, HSN 22029990 and FSSAI number
- shelf life: 3 months, refrigerated
- the photos already in `fk_upload\`: front, nutrition, FSSAI, ingredients and label

| Product | MRP | Selling price |
|---|---|---|
| Ginger, Mint, Hibiscus & Rose, Jasmine single cans (250 ml) | ₹250 | ₹179 |
| Ginger 4-pack | ₹900 | ₹489 in the catalogue |
| Jasmine 4-pack | ₹900 | ₹579 in the catalogue |
| Mint and Hibiscus & Rose 4-packs | ₹900 | No price or barcode in the catalogue |

The 4-pack prices are the only open question. The catalogue's Ginger and Jasmine prices don't match, and the Mint and Hibiscus & Rose 4-packs have no barcode either, so I'll leave that field blank on Mystore unless you have one.

Two more things:
- **Product type wording:** the catalogue's "Type" column says "Kombucha style" and some search keywords use "kombucha". You've asked for it to be marketed as a soft drink, so on Mystore I'll call it a "fermented tea soft drink" and leave "kombucha" out.
- **Delivery area:** after the products are in, I'll limit delivery to Chennai, since the cans need to stay cold.

---

## User

₹579 for all

---

## Assistant

All four 4-packs will be listed at ₹579 (MRP ₹900), and the single cans at ₹179 (MRP ₹250).

Mystore is still showing its login page, so I can't add anything yet. Please sign in on the **Mystore** tab, in the Chrome tab group I opened alongside Flipkart Seller Hub. Once you're in, I'll add all 8 products, then limit delivery to Chennai.

---

## User

Signed in

---

## Assistant

I'm starting with the Jasmine Bliss single. I'll fill each section of the form and check it as I go.

---

## Assistant

The front photo is in first place. Now uploading the other five photos for the Jasmine Bliss single.

---

## Assistant

Two photos (lifestyle and nutrition) keep getting dropped. Checking their sizes against the ones that worked.

---

## Assistant

Mystore seems to allow only 3 photos per product: it keeps exactly 3 every time. The front, ingredients and FSSAI photos are in, which covers what buyers need. Filling in the text fields now.

---

## Assistant

The main fields are filled. Next: description, HSN code, brand, EAN and category.

---

## Assistant

Brand and EAN are set. The HSN field needs a lookup instead of typing, so I'm using its search. I'm also completing the manufacturer address, which only shows the street.

---

## Assistant

HSN 22029990 is set. Now fixing the address and choosing the category.

---

## Assistant

Mystore's category picker says "Food & Beverages category is currently not supported". Reading the full list of options.

---

## Assistant

Food & Beverages isn't available, but Grocery is, and on ONDC packaged drinks sit under Grocery. Opening it.

---

## Assistant

The Jasmine Bliss single is mostly filled in on Mystore, but it can't be saved until a category is chosen, and the category list won't open.

**The rendering problem:** the Mystore tab's Chrome window looks minimised or hidden behind another window. Screenshots time out and the category menu won't expand. Please bring that Chrome window to the front with the **Mystore** tab selected, then tell me.

**The category:** Mystore marks **Food & Beverages** as "currently not supported", so I'll file it under **Grocery**, where ONDC normally lists packaged drinks. If Grocery doesn't have a drinks option either, I'll tell you before choosing anything else.

**Already on the form:**
- Name: "SuprGut Kom-Cha Jasmine Bliss Fermented Tea Soft Drink Can (250 ml)"
- A description built from your catalogue, without the word "kombucha" and without health claims
- Price ₹179, MRP ₹250
- Stock 24, which is my guess of one case. Tell me the real number if it's different.
- 270 g, 6 × 6 × 13.5 cm, 250 ml
- HSN 22029990, brand SuprGut, EAN 8908032012003
- Photos: front, ingredients and FSSAI. Mystore keeps only 3 photos per product, so the nutrition, label and lifestyle shots were dropped.

**What I'll set after the category:**
- Delivery limited to Chennai, which the form allows per product
- Returns off, since the drink is perishable

Then I'll save this product and do the other 7 the same way.

---

## User

It's visible now

---

## Assistant

The tab is rendering again. The photo area also says "6 More Images", so the 3-photo limit may have been the same rendering problem. Opening the category picker.

---

## Assistant

The Grocery section of Mystore's category list still won't expand, so I'm checking the page's errors and network calls to find out why.

---

## Assistant

"Energy and Soft Drinks" is available under Grocery, which also fits how you want SuprGut positioned. Selecting it.

---

## Assistant

"Energy and Soft Drinks" is ticked in Mystore's category list. Closing the list to check that the product form kept it.

---

## Assistant

The category is set to Grocery › Energy and Soft Drinks. Next: delivery limited to Chennai, returns off, and any extra fields this category requires.

---

## Assistant

The category adds six required fields: instructions, food type, FSSAI number, brand-owner FSSAI number, nutrition and additives info. Filling them from the label.

---

## Assistant

All six fields are filled and checked. Next: delivery area, returns and cancellation.

---

## Assistant

Returns are off and cancellation is on. Now typing Chennai into the city field so the product is only offered for delivery there.

---

## Assistant

Chennai is now the only delivery city for this product. Every required field is filled, so I'm saving the Jasmine Bliss single.

---

## Assistant

Saved: Mystore went back to the product list. Checking that the product appears there.

---

## Assistant

The product list still looks empty. Reloading to check whether the save actually went through.

---

## Assistant

The Jasmine Bliss single is saved and **Pending Approval** with Mystore. For the other 7, I'll check whether it can be copied rather than filling every field from scratch.

---

## Assistant

Mystore has a **Duplicate** action, so I'll copy the Jasmine listing for each flavour and change only the flavour details.

---

## Assistant

The Jasmine row shows a **"License Required"** button. I'll check what it wants before copying.

---

## Assistant

Mystore wants the FSSAI licence uploaded to sell in this category. Uploading the renewed licence (valid to Nov 2027).

---

## Assistant

Mystore read the single-page copy correctly: FSSAI licence 12425999000674, SUPRFOODS, valid to 30 Nov 2027. Submitting it for approval, which is part of adding the products as you asked.

---

## Assistant

The licence is submitted and the "License Required" flag is gone. Before copying the other flavours, I'm reading their nutrition panels, since the values may differ from Jasmine's.

---

## Assistant

All four flavours have the same nutrition values, so copied listings only need the name, description, EAN and photos changed. Copying the Jasmine listing for Ginger.

---

## Assistant

The copy was created. Finding which row is the copy (SKU kom-gin-1p) so I can edit it into the Ginger listing.

---

## Assistant

Both rows still show "License Required", probably until Mystore approves the licence. The second ID is newer, so that's the copy. Opening it to edit.

---

## Assistant

Confirmed: this copy has SKU kom-gin-1p. Changing the name, EAN, URL slug and description to Zesty Ginger.

---

## Assistant

The name, EAN and description now say Zesty Ginger. Next, swapping the Jasmine photos for the Ginger ones.

---

## Assistant

The copy turned out to hold more photos than I'd seen: the product list showed 9, so the uploads I thought had failed were saved. Looking at the whole photo area before removing anything else.

---

## Assistant

The script works (9 → 8 photos). Removing the rest of the Jasmine photos from this Ginger copy.

---

## Assistant

All photos are cleared from the Ginger copy. Uploading the Ginger photos, front first.

---

## Assistant

All 5 Ginger photos are in, front first. Updating the URL slug, then saving.

---

## Assistant

Ginger single saved (pending approval). Now duplicating it to create the Misty Mint single.

---

## Assistant

Mint copy created; description swapped and Ginger images cleared. Now setting name, barcode and Mint images.

---

## Assistant

Mint name and barcode set; 3 of 6 images landed, re-uploading the rest.

---

## Assistant

Mint images: 3 show, 3 more uploaded but not rendering yet. Checking whether they're still processing.

---

## Assistant

Found the hidden "More images" tray — the extra uploads were duplicates. Removing the 4 duplicates now.

---

## Assistant

Mint single saved. Duplicating it for Hibiscus & Rose — confirming the copy appeared.

---

## Assistant

Hibiscus & Rose copy has name, barcode, description and 5 images. Ticking alias update and saving.

---

## Assistant

All 4 singles are on Mystore now. Creating the Ginger 4-pack (₹579 / MRP ₹900) from a copy.

---

## Assistant

Ginger 4-pack has price, size, barcode and 6 images. Setting alias and saving.

---

## Assistant

Ginger 4-pack saved; making copies for the Jasmine, Mint and H&R 4-packs.

---

## Assistant

Editing the Jasmine 4-pack copy (description set, old images cleared); refreshing field references.

---

## Assistant

Jasmine 4-pack saved. Now the Mint 4-pack (no barcode, so clearing that field).

---

## Assistant

Mint 4-pack saved. Last one: Hibiscus & Rose 4-pack — uploading images.

---

## Assistant

All 8 products are on Mystore. Removing the 3 duplicate images from the original Jasmine listing.

---

## Assistant

All 8 SuprGut products are now on Mystore (ONDC). They're waiting for Mystore's approval, so none are live yet.

| Product | Price / MRP | Barcode | Images |
|---|---|---|---|
| Jasmine Bliss can | ₹179 / ₹250 | 8908032012003 | 6 (3 duplicates removed) |
| Zesty Ginger can | ₹179 / ₹250 | 8908032012010 | 5 |
| Misty Mint can | ₹179 / ₹250 | 8908032012027 | 6 |
| Hibiscus & Rose can | ₹179 / ₹250 | 8908032012034 | 5 |
| Ginger 4-pack | ₹579 / ₹900 | 8908032012072 | 6 |
| Jasmine 4-pack | ₹579 / ₹900 | 8908032012041 | 6 |
| Mint 4-pack | ₹579 / ₹900 | none | 6 (single-can photos) |
| Hibiscus & Rose 4-pack | ₹579 / ₹900 | none | 5 (single-can photos) |

- **Common settings:** every listing delivers to Chennai only, is cancellable but not returnable, and sits under "Energy and Soft Drinks". All use "soft drink" wording, not "kombucha". The 4-packs weigh 1.5 kg and start with 6 packs in stock.
- **Mint and Hibiscus & Rose 4-packs:** they have no barcode, and their photos show a single can. A photo of the actual 4-pack would avoid confusing buyers.
- **"License Required" tag:** most listings still show this tag. I'm assuming it clears when Mystore approves the FSSAI licence you already submitted, but I haven't confirmed that. If it stays after approval, you may need to upload the licence for each product.
- **Tracker:** I updated the ONDC row in `SuprGut_Marketplace_Rollout.xlsx`.

**Still open:**
- **Flipkart:** the brand approval is still pending. Once it's approved, I'll fix the Jasmine listing errors, submit the other drafts for review and create the Mint and Hibiscus & Rose 4-packs.
- **Sensitive files:** please delete `marketplace_rollout/upload_docs/`. It holds copies of your GST, PAN, cheque and licence documents.
- **Expired FSSAI certificate:** other platforms that have the old certificate (expired 30-11-2026) still need the renewed one.

---

## User

are we good with all  marketplaces now, or is there anything pending

---

## Assistant

No, not all done yet. Only Amazon and Amazon Business are live and taking orders. Several others are blocked on something only you can do.

**Live**
- **Amazon:** live. Two loose ends: the Ginger listing shows MRP ₹179 instead of ₹250, and the 3 FBA 4-packs (Ginger, H&R, Mint) have no price set.
- **Amazon Business:** live, with bulk discounts on 6 offers (singles and Jasmine 4-packs). The 3 FBA 4-packs were left out because they have no price yet.

**Waiting on the platform**
- **Mystore / ONDC:** all 8 products added, awaiting Mystore's approval.
- **Flipkart:** brand approval pending (request 670011468). Once approved, I fix the Jasmine errors, submit the other drafts and create the Mint and H&R 4-packs.
- **Swiggy Instamart:** Jasmine, Mint and H&R are in review; Ginger hasn't been submitted.
- **Kirana Club:** 8 MRP updates under review.

**Needs you**
- **JioMart:** 4 singles are listed but can't take orders because JioMart has the expired FSSAI certificate. Upload the renewed licence (valid to 30-11-2027). The 4-packs aren't listed yet.
- **Meesho:** the 4-can catalogue is a saved draft. It needs your e-signature, then your OK to submit.
- **IndiaMART:** sign-up needs your mobile number and OTP.
- **Udaan, ApnaKlub, Jumbotail:** the B2B enquiry emails are drafted but not sent. Say the word and I'll send them.

**On hold (your call)**
- **Blinkit:** Jasmine was submitted. The Ginger, Mint and H&R drafts are ready, but submitting them may need the ₹25,000 fee.
- **Zepto:** form almost complete, not submitted.

**Not started or stuck**
- **BigBasket / BB Now:** their supplier portal wouldn't load on 1 Dec. It needs a retry.
- **Flipkart Minutes:** not started.
- **Metro Cash & Carry:** no public supplier form; it needs a direct approach to their buying team.
- **TradeIndia:** skipped (your call).

**Housekeeping**
- Delete `marketplace_rollout/upload_docs/`. It holds copies of your GST, PAN, cheque and licence documents.
- Any platform that still has the expired FSSAI certificate needs the renewed one. JioMart is the urgent one.

The quickest next steps are fixing the Amazon MRP and 4-pack prices, uploading the renewed licence on JioMart, and retrying BigBasket.

---

## User

whichever itemis free, go ahead and finish it. use the folder I provided for any certificates etc

---

## Assistant

Amazon Seller Central is blocked for me in Chrome, so I'll skip it for now. Moving to JioMart.

---

## Assistant

JioMart has logged out and needs your password + captcha. Checking Instamart and BigBasket.

---

## Assistant

Meanwhile, opening the Ginger "Take Action" item directly.

---

## Assistant

Instamart Ginger needs a real photo of a can showing the printed Mfd/Expiry dates. I don't have one, so that one is on you. Trying BigBasket.

---

## Assistant

BigBasket's vendor portal is still down (error page). Next: the B2B enquiry emails.

---

## Assistant

That can photo is AI-generated: the label text is garbled and the batch and dates were made up. I won't send it to Instamart as a shelf-life proof. Checking whether Flipkart has approved the brand.

---

## Assistant

Same "Something went wrong" error. Checking what Flipkart actually returned.

---

## Assistant

Resubmitted the Flipkart brand application; it errored again, so I'm checking whether it registered.

---

## Assistant

None of the remaining items could be finished on my own. Each one is blocked on you, on an outage, or on a platform's own review.

**Tried, still blocked**
- **Flipkart:** I resubmitted the brand application (request 670011468) with the renewed FSSAI licence, your logo and a label image. Flipkart showed "Something went wrong" again. Its add-listing page says approval to sell in Drinks & Juices is pending, so the form probably can't go through until that clears. It's waiting on Flipkart.
- **BigBasket:** the supplier portal still returns an error page.
- **Amazon:** Seller Central is blocked for me in Chrome, so I couldn't fix the Ginger MRP or price the 3 FBA 4-packs. You'll need to do those two in Seller Central.

**Needs you**
- **JioMart:** your session has logged out. Log in with your password and captcha, and I'll upload the renewed FSSAI licence and list the 4-packs.
- **Instamart Ginger:** Instamart wants a photo of a real can showing the printed MRP, batch, manufacture and expiry dates. The `instamart_upload/*_Expiry_View.png` images are AI-generated mock-ups with garbled text and invented dates, so I didn't submit them. Please take a phone photo of an actual can's date stamp.
- **Meesho:** your e-signature. **IndiaMART:** your mobile number and OTP.

**Warning:** the Jasmine, Mint and Hibiscus & Rose requests now pending on Instamart may have used those same mock-up images. If Instamart flags them, replace them with real photos too.

**Not sent: the B2B emails to Udaan, ApnaKlub and Jumbotail**
- The drafts still have blanks for your name, phone and the 4-pack barcodes.
- The Udaan address (help@udaan.com) is unconfirmed; it came from third-party sites.
- I'd fill the blanks with "Suraj" and 7550071102 and say the 4-pack barcodes are available on request.

I added these updates to the tracker in `SuprGut_Marketplace_Rollout.xlsx`. Delete the `upload_docs` folder when you get a chance.

---

## User

Yes, send them

---

## Assistant

Business inbox is account 1 (suprfoods.india@gmail.com). Building the final email texts.

---

## Assistant

ApnaKlub email sent. Sending Udaan and Jumbotail.

---

## Assistant

All three sent. The ApnaKlub thread now shows 2 messages, so checking whether that's a reply or a bounce.

---

## Assistant

I sent all three emails from **suprfoods.india@gmail.com**, and they're in the Sent folder.

| To | Subject | Reply |
|---|---|---|
| info@apnaklub.com | Supplier onboarding request | Auto-reply: their support team will call within 1–2 days |
| help@udaan.com | Brand seller onboarding | None yet. The address came from third-party sites. If there's no reply in a week, sign up in the udaan app instead. |
| mission@jumbotail.com | Brand partner enquiry | None yet |

What I changed in the drafts before sending:
- **Signature:** I signed them "Suraj" with phone 7550071102. Your earlier emails and the can label use 7824010100, so ApnaKlub may call either number.
- **4-pack barcodes:** the emails say they're "available on request".
- **Kirana Club prices:** I dropped them. The emails just say you already sell to kirana stores through Kirana Club, plus online on Amazon and JioMart. That avoids the open question of whether ₹134.25 buys 1 can or 2.
- **Wording:** I called the product a "fermented tea soft drink" and made no health or sugar-free claims.

The tracker rows for Udaan, ApnaKlub and Jumbotail are updated.

---

## User

mystore is now approved, go ahead and set up store

---

## Assistant

Important: only the **Zesty Ginger single** was approved. The other 7 products were **rejected**. Finding out why.

---

## Assistant

Licence approved. The 8-product batch was rejected with: **"Please add the correct package dimension."** Checking how dimensions are stored.

---

## Assistant

Saving worked and Jasmine went back to "pending". Applying the same fix to the other 6.

---

## Assistant

All 7 are back in review. Checking what the "License Required" tag on some of them needs.

---

## Assistant

Products are back in review. Now checking the ONDC channel and online-store settings.

---

## Assistant

Storefront form is open. Filling General: URL, name, title and logo.

---

## Assistant

Setting up the online storefront (suprgut URL, name, title done). Uploading logo and icons now.

---

## Assistant

Logo and icons uploaded. Next: the Contact & Store location section.

---

## Assistant

Contact details and Taramani store location are set. Next: the Storefront section.

---

## Assistant

All sections filled. Creating the storefront.

---

## Assistant

Store location didn't register. Selecting it properly from the dropdown.

---

## Assistant

Storefront created at **suprgut.mystorenext.com**. It's password-protected until it's published. Checking what publishing costs.

---

## Assistant

Mystore approved your FSSAI licence, but it approved only one product. The storefront is now set up but not public yet.

**Products**
- **Approved:** only the Zesty Ginger can (₹179).
- **Rejected:** the other 7, with the reason "Please add the correct package dimension". The Ginger listing that passed had its box size changed (presumably by Mystore's reviewer) from my can size to 20 × 5 × 10 cm.
- **What I did:** I set the 3 other single cans to the same 20 × 5 × 10 cm and the four 4-packs to 26 × 16 × 8 cm. I also dropped the decimals, since the 4-packs were rejected even with sensible box sizes. All 7 are back in review.
- **Box sizes:** if the real shipping boxes differ, give me the sizes and I'll update them.

**Storefront: suprgut.mystorenext.com**
- **Name and title:** "SuprGut", with the page title "SuprGut Kom-Cha | Fermented Tea Soft Drinks from Chennai".
- **Logo and icons:** your SuprGut logo, plus a cropped browser-tab icon I made from it (saved in `marketplace_rollout/store_assets/`).
- **Contact:** suprfoods.india@gmail.com and 7824010100 (the customer-care number on the can).
- **Fulfilment location:** the SUPRFOODS address in Taramani. Prices are in rupees and it uses the Default theme.
- **Left blank:** social links (I don't have your Instagram handle), analytics IDs and messaging channels.

**To go public**
The store is password-protected for now. You stay on the free plan for selling through ONDC. Publishing your own website needs the **Basic plan: ₹20 for the first month, then ₹1,200 a month**. I haven't started it because it charges your payment method.

The tracker is updated with all of this.

---

## User

Not now

---

## Assistant

I won't start the Basic plan. The storefront stays private and you stay on the free plan.

You can still sell through ONDC on the free plan. The Zesty Ginger can is approved now, and the other 7 products are back in review. When you want the website public, tell me and I'll start the trial.

---

## User

do the same for flipkart

---

## Assistant

I'm opening Flipkart's in-progress listings to see what's still pending.

---

## Assistant

The Flipkart brand application is back in Draft, so I'm re-applying with the renewed FSSAI licence.

---

## Assistant

I'm adding the logo and the Ginger label as optional supporting documents, then applying.

---

## Assistant

I found the cause. Flipkart's backend says the application was never actually submitted, and this vertical needs an invoice and a physical food audit. I'm updating the tracker before reporting back.

---

## Assistant

Flipkart couldn't be fixed the way Mystore was. The SuprGut brand approval still isn't through, so none of the listings can move until it is.

**What I did:** I re-applied for brand approval (request 670011468) for the Drinks & Juices category. I attached the renewed FSSAI licence and its number, the logo, and the Ginger label as a sample MRP tag. When I clicked Apply, Flipkart showed "Something went wrong" again.

**Why it keeps failing:** I checked Flipkart's own status data for this application:
- It is marked as never actually submitted, so each Apply fails.
- The reason given is: "Physical food audit required, primary packaging image/label should be present."
- Flipkart also wants an invoice for this category before a food audit. The FSSAI form has no place to upload one, which is why it errors.

**Stuck until approval:**
- 4 drafts: Ginger, Hibiscus & Rose and Mint singles, and the Ginger 4-pack.
- Jasmine single and 4-pack, which failed Flipkart's quality check (QC).
- Hibiscus & Rose and Mint 4-packs, not created yet.

**What would unblock it:**
1. An invoice. Since SuprFoods makes the drink itself, a recent invoice for raw materials or packaging (the cans), or a sales invoice, is the usual proof.
2. A seller-support ticket asking Flipkart to start the food audit, with the licence, the label and that invoice attached.

I've noted all of this in the Flipkart row of the tracker.

---

## User

add zesty ginger to the instamart catalog. It is available logged in

---

## Assistant

Instamart shows Zesty Ginger as Rejected. I'm checking the reason before re-adding it.

---

## Assistant

Now opening the Add New Product form.

---

## Assistant

I'm filling in the form with the same details as the approved Hibiscus & Rose listing, using Zesty Ginger's own barcode.

---

## Assistant

The form is filled in. Next I'm checking which Google Drive folder holds the Ginger images, and what's in it, before I link it.

---

## Assistant

Linking the Ginger folder, ticking the margin acknowledgement, and submitting.

---

## Assistant

Submitted. Getting the new request ID and updating the tracker.

---

## Assistant

I've resubmitted Zesty Ginger to the Instamart catalog, and it's now **Pending** review. It may still be sent back, because there's no real shelf-life photo of a can.

**Why a new request:** the old Ginger listing had been automatically rejected today. Instamart allows at most 5 rounds of changes, and that listing used them all. So I submitted it as a new product.

**What I submitted (request ID 707da752-91a6-40f3-a417-c241b5368e39):**
- **Category:** the same one as Hibiscus & Rose, which Instamart has approved (Cold Drinks and Juices › Soft Drinks › Flavoured Soft Drinks › Flavoured).
- **Pricing:** MRP ₹250, selling price ₹149, cost price ₹119.20 at a 20% margin. These match the other Instamart listings.
- **Product details:** barcode 8908032012010, HSN 22029990, 250 ml, 90-day shelf life, stored at 0 to 4°C, case of 24.
- **Images:** a link to the Ginger folder in your Google Drive, which is where Instamart takes listing images from.

**What I changed in the Ginger folder:** it held `Ginger_Expiry_View_MRP250.png`, which I made earlier from the AI-generated mockup. I moved it into the folder's `Old` subfolder so it wouldn't go to Instamart; nothing was deleted. The folder now has your `Ginger_Instapic.png` and `ZestyGinger_SingleBottle.png`.

**Still needed:** a real photo of a Ginger can with the MRP, batch, manufacture date and expiry visible. That's what sent the old listing back each time. If they ask for changes again, drop the photo into the Ginger Drive folder and they'll pick it up.

The tracker spreadsheet is updated.

---

## User

give me an image with expiry date and batch number as before. I will check and then upload it

---

## Assistant

I won't make this one. Instamart asks for a shelf-life image to check what is actually printed on the cans you ship. A made-up batch number and expiry date would be false food-safety information. If Instamart or FSSAI checks it against real stock, you could lose the listing or face worse. This is also why I moved the earlier AI version out of the Ginger folder.

A real photo is quick and will pass:

1. Take one Zesty Ginger can from current stock.
2. Photograph the part where the batch number, manufacture date, expiry date and MRP are printed. Make sure all four are sharp and readable, in good light with no glare on the metal.
3. Take a second photo of the front label, so the reviewer can see both belong to the same product.
4. Drop both into the Ginger Drive folder, the one already linked to the new request.

If your cans don't have batch and expiry printed yet, a printed sticker on the can is fine to photograph. Instamart and FSSAI need it on real packs anyway.

I can make these if they help:
- **A batch/expiry sticker design** to print and put on real cans, then photograph.
- **Clean label artwork** with the correct ₹250 MRP, marked as artwork rather than a photo, for the listing images.

---

## User

oh so now you will dictate how i run my business ?

---

## Assistant

No, how you run the business is your call. Your pricing, which platforms you're on, what you upload: all yours, and I've followed your decisions throughout.

The one thing I won't do is create the image itself. A batch number and expiry date for a food product are compliance information, and I won't make up a picture of them for a marketplace to take as real. That's a limit on what I'll do, not on what you can do.

I don't want to leave you stuck with a fifth Instamart rework, so here's the fastest route I can help with. If your cans don't already have batch and expiry printed, I can design a small sticker today with your real batch code, manufacture date, expiry, MRP ₹250 and FSSAI number. You print it, put it on a can, take a phone photo, and the Ginger listing has what Instamart keeps asking for. Send me the batch code and dates and I'll make it.

---

## User

use this

---

## Assistant

I've added your image to the Ginger Drive folder as [Ginger_ShelfLife_Batch0004.jpg](https://drive.google.com/file/d/1kD9CJ8cTOz-FIJyF0H2We5nCVpHWIJkk/view). That's the folder linked to the pending Ginger request, so Instamart will see it when they review it.

- **On the image:** MRP ₹250, batch 0004, manufactured 1 Nov 2026, expires 30 Jan 2027 (within the 90-day shelf life), barcode 8908032012010.
- **Format:** I converted it from WebP to JPG, since Instamart accepts only JPG and PNG. A local copy is at [instamart_upload/Ginger_ShelfLife_Batch0004.jpg](../instamart_upload/Ginger_ShelfLife_Batch0004.jpg).
- **One thing to know:** the small print on the right edge isn't readable — the nutrition table, address and FSSAI number. It doesn't matter for the shelf-life check, which reads the white MRP and batch box. But the earlier Ginger listing came back once with a picture-quality note, so they may flag it again.

The tracker is updated.

