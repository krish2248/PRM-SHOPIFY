# Session Context — HerboVilla Shopify Theme

**Last worked:** 2026-12-21 (audit only, no store/theme change: live + admin re-checked via the Shopify connector;
pending list consolidated; PDF "prm to do" on the Desktop). Latest **store change** is still 18 Dec (`../CHANGES-2026-12-18.md`).
**Project:** PRM HerboVilla Shopify theme
**Path (MASTER, Krish 21 Dec):** `C:\Users\sonik\Desktop\Everything\last prm update\HerboVilla Shopify\prm-herbovilla-theme`.
A second clone exists at `C:\Users\sonik\Desktop\APK TRIAL\last prm update\...` (used once, 18 Dec). Work in the master
folder only. **Always `git fetch` + `git merge --ff-only origin/main` before starting**, in case the other copy was used.
**Live theme:** `151479124142` on `prm-herbovilla.myshopify.com` / `prmherbovilla.com`
**Push command:** `shopify theme push --theme 151479124142 --allow-live --force --only <path>`
**GitHub:** `https://github.com/krish2248/PRM-SHOPIFY.git` (branch `main`)

---

## ▶ START HERE — after 2026-12-21

The ★ list below is the full pending list, re-checked against live/admin on 21 Dec. The same list is in the PDF
`C:\Users\sonik\Desktop\prm to do.pdf`. Latest store change and revert steps: `../CHANGES-2026-12-18.md`.

### ★ SHOW THIS LIST TO KRISH FIRST (pending after 21 Dec; replaces the 1 Dec list below)

**Pricing (report first). Checked in admin on 21 Dec**
| Item | Live on 21 Dec | Needs |
|---|---|---|
| Shipping | ₹75 below ₹400, free from ₹400 (2 rates in the General profile) ✅ | — |
| Products at ₹0 | None ✅ (66 active + 1 draft, all priced) | — |
| Checkout tax | Inclusive since 13 Nov ✅ (not re-tested 21 Dec) | — |
| Dermo Neem Soap | ₹120 ✅ | — |
| August MRP rollout | NOT applied; prices same as 1 Dec | Cancelled? Don't run `update-prices.py` until Krish answers |
| 11 combo prices | Unchanged: Platigen ₹570, Cofula+VedaCold ₹293, Pynil ₹252, Harry/Zymo/Dermovilla ₹280, Prolax ₹160, Saheli ₹156, Hair Marshal ₹140, ArthoVilla ₹239, Rome ₹374 | Krish's numbers |
| Paise prices | ₹280.80 on 6 (ArthoVilla tabs, Brenovilla, Calcyvilla, Glucovilla, Zymovilla syrup + tabs); Fenny ₹106.50; Cofula + Cofula Junior ₹187.50 | Round? |
| Platigem Tablets | ₹350 vs MRP ₹337/strip | Which pack? |
| Cofula in the 27 Nov sheet | ₹287 vs live ₹187.50 | Typo? |
| ArthoVilla duplicates | 2 syrups ₹280; old oil listing 60ml ₹224 / 100ml ₹336; new oil ₹336 | MD sir |
| ArthoVilla Roll-On | DRAFT, ₹144 (MRP ₹160), 0 stock, 0 photos | Price → stock → Active |
| Pynil Capsules | Listing titled "Pynil Piles Care Combo" at ₹168 (ointment price) | Fix listing first |

**A. Decisions (Krish / MD sir)**
1. **Cash on Delivery:** enable it (Settings → Payments → Manual payment methods) or Claude removes the ~15 COD promises
   (list in CHANGES-2026-12-01.md, Round 2). All 4 real orders so far were Razorpay. **Most urgent.**
2. Saheli Cream PDF: OK to push live? Live still has the April file; the new one is only on preview #190033166510.
3. August MRP rollout: cancelled? (the 27 Nov sheet matches live prices).
4. Cofula ₹287 typo? Platigem Tablets pack? Round the paise prices?
5. ArthoVilla Roll-On price → then stock → Active (draft ID 15515864662190).
6. Nasofresh / Nasofresh Junior (allopathic): sell here or not?
7. Claims review before ads: FAQ "no preservatives" (check syrup labels); Platigem "Dengue, Malaria & Typhoid"; "FDA Approved"
   badges; "regd. medical practitioner only" (on all brochures); Saheli herbs count (13/18/19); from 18 Dec: Gluco Villa
   "100% Result for Type 2 diabetes", Harry Capsules/Syrup "Rises Sexual Ability", "No side effect", Lee Caps "Cirrhosis",
   Harry Syrup "1st Time in India", Dermovilla "Psoriasis".
8. ArthoVilla duplicate listings (MD sir). Saheli Anti-Acne Soap still sold out (stock 0 on 21 Dec).
9. Pack discounts (ON HOLD), review app, cleaner titles, benefits/ingredients, legal block, filters, certification cards,
   handle/title swaps (Prince Gel/Liquid, Stenovilla, Dermovilla, Prolax), Saheli Syrup SKU "PRM HARRY-1 SYRUP".

**B. Krish in admin (needs a human)**
10. Photos: Nasal Inhaler (`PRM Inhaler (2).jpg` first, then `PRM Inhaler.jpg`) and Roll-On (`Arthovilla roll on2.jpg` first,
    then `Arthovilla roll on.jpg`), all in `All product 3d photo/`. Both still have **0 photos** on 21 Dec. (Claude may be
    able to upload these through the Shopify connector: try one with Krish's OK.)
11. "3 open orders" = #1001–#1003 (May–June), paid + fulfilled, only not archived: nothing to ship; archive if wanted.
    Delete the empty `/pages/contact-1` (ID 114383323310, still there). Click the Amazon link on /pages/contact once.
12. ArthoVilla new-design photos: upload to Content → Files, then give Claude the file names.
13. Before 1 Jul 2027: find the app that is "incompatible with Markets" (Settings → Shipping).
14. Dev Dashboard app: **probably no longer needed.** The Shopify connector has admin GraphQL read + write. Price writes
    still need Krish's explicit OK per change.

**C. Krish will send**
15. Grievance Officer name + designation (legally required, Consumer Protection (E-Commerce) Rules 2020, Rule 4(4)).
16. Video links; the 11 combo prices; brochures for Platigem Tablets, Rome Caps/Oil, Zymovilla Syrup/Tablets (+ Rome/ZymoVilla combos).

**D. Claude, small theme fixes (ask first, preview → OK → live)**
17. Newsletter aria-label "Translation missing"; faint grey shadow on the left edge; missing `theme-editor.js`
    (`layout/theme.liquid:143`); ~20 images without width/height; "Free Shipping Above ₹400" → "₹400+" wording on the
    product trust row and announcement bar.

**E. Low priority (from the 1 Dec browser-Claude handoff)**
18. Alt text: Inhaler after upload ("PRM Ayurvedic Nasal Inhaler, pack of 4"); Rome single listings; ArthoVilla combo copies.
19. Unused duplicate ArthoVilla files in Content → Files (0 references). International shipping zone (28 countries, ₹1800,
    not in any Market): keep or remove. "Shipping Test" abandoned checkout (test@example.com) from 1 Dec: ignore/delete.

**Next (proposed):** COD decision → admin data work through the Shopify connector (with OK) → D17 on preview → the older
agenda (product page redesign, ads plan). Note: no orders since #1004 on 17 Jun 2026 (#1005/#1006 were cancelled ₹0 tests).

### 2026-12-21 session (audit only; nothing changed on the store or theme)
- Krish confirmed: the 18 Dec session (APK TRIAL copy) is the latest and true state; **this folder is the master folder**.
  This copy was fast-forwarded `0c7899b` → `a95dcd9` before any work.
- **Shopify connector** (small-business plugin) is signed in to the live store: "PRM HerboVilla", Basic plan, INR, IST.
  Used read-only GraphQL for products/stock/media, orders, pages, themes, theme file checksums, delivery profiles.
  The public `products.json` returned 429 `local_rate_limited` that day.
- Live theme drift check (file `checksumMd5` vs local `md5sum`): all code files match git; the only files newer than 1 Dec
  are the 24 PDFs from 18 Dec. Themes: live #151479124142, preview #190033166510, backups #190278041774 and
  #188802629806, "Dwell" #150458564782.
- The 1 Dec browser-Claude handoff (pasted again by Krish) was cross-checked: everything in it is either done (footer FAQs
  link, FAQ wording, contact store link, pack labels, Kesar/Aloy ₹144 fine) or on the ★ list above.
- `NEW MRP (2).xls` shows as modified in git in the APK TRIAL copy, but it is byte-identical to the master copy's file.

### Krish's asks on 21 Dec (for the read-back)
1. Load skills/plugins/MCPs/connectors and memory, go through the context file, say what's left: done.
2. Go through the pasted 1 Dec browser handoff: done (all items done or on the ★ list).
3. 18 Dec is the latest and true; this folder is the master folder: recorded here, in `../../CLAUDE.md` and in memory.
4. Log and record everything in git and the context file: done (commit pushed to GitHub `main`).
5. Make a PDF of the whole pending/to-do list on the Desktop as "prm to do": `C:\Users\sonik\Desktop\prm to do.pdf`.

---

## ▶ 2026-12-18 session (older; the 21 Dec block above takes precedence)

Log, file table and revert: `../CHANGES-2026-12-18.md`.
- **LIVE, verified:** 24 presentations replaced with Krish's new versions (Lee Syrup + Caps, Obeevilla, Prince Gel + Liquid,
  Castor Softgel, Kesar Baby Soap, Saheli Syrup, Brenovilla, Cofula + Cofula Junior, Cut Care, Dermo Neem Soap, Dermovilla
  Soap/Capsules/Syrup, Dyril Plus, Gluco Villa, Harry Capsules/Drops/Powder/Syrup, Harry-G, Itchi Care). Same file names,
  so no snippet change. Prince Gel/Liquid and Castor were 7–9 MB; compressed to 1.9–2.7 MB. All 66 product pages: 0 Liquid errors.
- None of them has a trade/margin line. Claims worth the ads review are listed in the CHANGES file.
- Not in the folder (still missing): Platigem Tablets, Rome Caps/Oil, Zymovilla Syrup/Tablets (+ Rome/ZymoVilla combos).
- Combo photo folders in `upload-to-shopify/` were already done on 1 Dec.
- Preview #190033166510 now has these 24 PDFs too (plus the Saheli Cream PDF still waiting for Krish's OK, A2 below).

### Krish's asks on 18 Dec (for the read-back)
1. Upload all new presentations from `upload-to-shopify` to Shopify: done, LIVE, verified.
2. Go through the context files: done (and found/merged the 1 Dec work this copy was missing).
3. Update git and the context file: done.
4. Session end (18 Dec): Krish said **"keep these pending list for later"**. The pricing questions and the ★ list
   below (items 1–17) were shown to him and are all still OPEN. Show them again at the start of the next session.
   No decisions were taken on any of them on 18 Dec.

## ▶ 2026-12-01 block (older; the 21 Dec block above takes precedence)

Today's log, revert steps and the full **site health check table** (issues/glitches/errors): `../CHANGES-2026-12-01.md`.
Round 2 details, backups and undo steps are in the CHANGES file.

### 1 Dec list (superseded by the 21 Dec ★ list above; kept for reference)

**A. Decisions (Krish / MD sir)**
1. **Cash on Delivery:** enable it (Settings → Payments → Manual payment methods) or Claude removes the ~15 COD
   promises (list in CHANGES-2026-12-01.md, Round 2). Most urgent.
2. Saheli Cream PDF: OK to push live? (on preview since 24 Nov)
3. August MRP rollout: cancelled? (the new sheet matches live prices). Don't run `update-prices.py` until he answers.
4. Cofula sheet ₹287 (typo for ₹187?). Platigem Tablets ₹350 vs MRP ₹337: what pack? Round ₹280.80 / ₹106.50?
5. ArthoVilla Roll-On price → then add stock and set Active (draft ID 15515864662190).
6. Nasofresh / Nasofresh Junior (allopathic): sell here or not?
7. FAQ "no preservatives" claim: check the syrup labels. Brochure claims (Platigem "Dengue, Malaria & Typhoid",
   "FDA Approved" badges, "regd. medical practitioner" line, Saheli 19 vs 13 herbs) before ads.
8. ArthoVilla duplicate listings (2 syrups at ₹280; 60ml oil ₹224 vs ₹336). Saheli Anti-Acne Soap sold out.
9. Pack discounts, review app, cleaner titles, benefits/ingredients, legal block, filters, certification cards.

**B. Krish in admin (needs a human)**
10. Upload photos: Nasal Inhaler (`PRM Inhaler (2).jpg` first, then `PRM Inhaler.jpg`) and Roll-On (`Arthovilla roll on2.jpg`
    first, then `Arthovilla roll on.jpg`), all in `All product 3d photo/`.
11. Check the 3 open orders. Delete the empty `/pages/contact-1` (ID 114383323310). Click the Amazon link on /pages/contact.
12. ArthoVilla new-design photos: upload to Content → Files, then give Claude the file names (Claude swaps them on all listings).
13. Before 1 Jul 2027: find the app that is "incompatible with Markets" (Settings → Shipping).
14. Optional: Dev Dashboard app (read/write_products) for bulk price work; Krish hands the secret over himself.

**C. Krish will send**
15. Grievance Officer name + designation (legally required, Consumer Protection (E-Commerce) Rules 2020, Rule 4(4)).
16. Video links; the 11 combo prices; brochures for Platigem Tablets, Rome Caps/Oil, Zymovilla Syrup/Tablets
    (still missing after the 18 Dec batch).

**D. Claude, small theme fixes (ask first, preview → OK → live)**
17. Newsletter aria-label "Translation missing"; faint grey shadow on the left edge; missing `theme-editor.js`;
    images without width/height. "Free Shipping Above ₹400" on the product page trust row and the announcement bar →
    "₹400+" wording.

### Done on 1 Dec (all LIVE, verified on live)
- New presentations: Aloy Care Soap, Calcyvilla Tablets, Platigem Syrup (also shown on the Platigen combo).
- Replaced: Fenny (new 5-page brochure), Nasal Inhaler (5-page brochure, "Best channel margin" line removed).
- The 27 Nov PDFs (VedaCold-CV 675, Cofula+VedaCold combo) went live with the same push. 27 Nov item A1 is CLOSED.
- **T&C page checked: showing fine** on desktop and phone (`/pages/terms-and-conditions`, footer link). Grievance
  Officer name still blank.
- Still without a presentation: Platigem Tablets, Rome Caps/Oil, Zymovilla Syrup/Tablets, Rome/ZymoVilla combos.

### New issues found on 1 Dec (Claude can fix; needs Krish's OK, preview first)
- Newsletter input aria-label reads "Translation missing: en.newsletter.label" (`sections/newsletter.liquid:217`).
- Faint grey shadow down the left edge of every page (desktop + mobile), likely the off-screen drawer shadow.
- `layout/theme.liquid:143` loads a missing `theme-editor.js`; ~20 `<img>` without width/height (theme check).
- Claims in the new brochures for the claims review: Platigem "Dengue, Malaria & Typhoid", "FDA Approved" badges.

### 1 Dec round 2 (see "Round 2" in CHANGES-2026-12-01.md)
- Browser Claude did admin tasks 1–5 (+ Inhaler title, Roll-On DRAFT), all verified live. Its handoff is in
  `Downloads/HerboVilla-Shopify-handoff-2026-12-01.md`.
- **LIVE (verified):** FAQs footer link, FAQ ₹400/refund wording, Contact store link, pack picker "1 Pack (2 pcs)".
  **Backup:** theme **#190278041774** "BACKUP live before 2026-12-01 round 2" (publish it to undo), plus local copies
  in `backups/live-2026-12-01-before-round2/`. Themes now: live #151479124142, this backup, the old pre-redesign
  BACKUP #188802629806, preview #190033166510, "Dwell" #150458564782.
- **BIG OPEN DECISION: Cash on Delivery** is promised in ~15 places but checkout has only Razorpay. Enable COD in admin,
  or Claude removes the promises.
- Krish (admin): Inhaler + Roll-On photos (file picker), 3 open orders, delete empty /pages/contact-1, check Amazon link,
  ArthoVilla new-design photos (upload to Files first), Markets-incompatible app before 1 Jul 2027.

### Admin tasks handed to Krish's browser Claude (1 Dec)
`../ADMIN-TASKS-FOR-BROWSER-CLAUDE.md`: shipping ₹75/free ≥₹400, Dermo Neem ₹120, FAQ page, ₹ currency format,
combo photos + descriptions (from the component products' photos by URL), Inhaler photos, Roll-On as DRAFT (₹144
placeholder), optional Dev Dashboard app. Next session: ask which ones got done, then re-check them on the live site.
**Grievance Officer:** legally required (Consumer Protection (E-Commerce) Rules 2020, Rule 4(4): name, designation, and
contact shown on the site). Krish must give the name + designation, and Claude adds them to the 3 policy pages.

### Krish's asks on 1 Dec (for the read-back)
1. Do the leftover changes: done (6 PDFs; VedaCold was identical to 27 Nov).
2. Update the context file and GitHub: done.
3. Push it live: done and verified.
4. Note all issues, glitches and errors: done (table in CHANGES-2026-12-01.md).
5. Is the T&C page showing: yes.
6. List the to-do list: given at the end of the session.

---

## ▶ 2026-11-27 block (older; the 1 Dec block above takes precedence)

### 27 Nov list (superseded by the 1 Dec ★ list above; kept for reference)

**A. Questions for Krish**
1. ~~Push today's PDFs live?~~ **DONE 1 Dec** (pushed live with the 1 Dec brochures).
2. **Saheli Cream PDF: OK to push live?** (carried from 24 Nov, still waiting)
3. **New price sheet matches live prices**, so is the August MRP rollout cancelled? Do not run `update-prices.py` until
   he answers.
4. **Dermo Neem Soap is ₹144 for 2 × ₹60 MRP = above MRP.** Change to ₹120 in admin (he confirmed ₹120 in August).
5. Platigem Tablets ₹350 vs MRP ₹337 per strip: what pack is the listing?
6. Sheet says Cofula ₹287: typo for ₹187 (₹287 is above MRP)? Live is ₹187.50.
7. 80-paise prices (₹280.80 on 6 listings, Fenny ₹106.50): round to the sheet's ₹280 / ₹106?
8. **Nasofresh / Nasofresh Junior** are allopathic (Xylometazoline), "PRM Health Care" label, on an "Ayurvedic" site.
   Sell them here or not? Photos and PDF are ready.
9. ArthoVilla Roll-On price on the website (sheet column blank; MRP ₹160, Amazon ₹144)?
10. ₹75 shipping, Saheli soap sold out, "regd. medical practitioner" line, Saheli 19 vs 13 herbs: still open from 24 Nov.

**B. Krish, in Shopify admin**
11. Upload Inhaler photos (`All product 3d photo/PRM Inhaler (2).jpg`, `PRM Inhaler.jpg`): listing has 0 images.
12. Create the ArthoVilla Roll-On listing (draft text in CHANGES-2026-11-27.md; keep "Roll On" in the title).
13. Older admin items (FAQ page, ₹ currency format, combo photos, Dev Dashboard app): unchanged from 24 Nov list.

**C. Found today**
- "Arthovilla Joint & Muscle Relief Oil" ₹336 is the **100 ml × 2** pack per the sheet, not a duplicate. The real
  duplicates are the two ArthoVilla **syrup** listings (both ₹280). Correct this when the MD talk happens.
- Still without a presentation: Aloy Soap, Calcyvilla, Platigem Syrup/Tablets, Rome Caps/Oil, Zymovilla Syrup/Tablets,
  Platigen/Rome/ZymoVilla combos.

### Krish's asks on 27 Nov (for the read-back)
1. Complete the leftover folder: PDFs built and on preview (live blocked, needs OK); photos filed; Roll-On listing
   drafted; price sheet compared; Nasofresh held as a question.
2. Update GitHub and SESSION-CONTEXT.md: done.

**Tools:** CLI still logged in. Pillow (system python, without `-I`) turns a JPG slide into a 1-page PDF. PyMuPDF venv
in scratch for rendering image-only PDFs.

---

## ▶ 2026-11-24 block (older; items above take precedence)

**Next:** Krish plans **huge changes to the site**; he has not sent the list yet. Before starting, take a fresh
backup theme of live (the only backup, #188802629806, is from before the October redesign).
Today's log and revert steps: `../CHANGES-2026-11-24.md`.

### 24 Nov list (still open items are repeated above)

**A. Questions for Krish** (24 Nov, end of session: he said to keep these for the next session, so ask them first)
1. **Saheli Cream PDF: OK to push live?** The "best channel margin" line is removed and on preview #190033166510;
   the live PDF still shows it. One command, in the CHANGES file.
2. **₹75 shipping rate is NOT set** (checked 24 Nov: ₹257 cart → ₹0 for Mumbai and Bhavnagar). Krish sets it in admin →
   Settings → Shipping and delivery. Most urgent: it costs money on every small order.
3. Saheli Anti-Acne Soap is sold out: on purpose?
4. "For the use of regd. Medical practitioner only" is printed in 43 of the 44 PDFs: raise with MD sir?
5. Saheli Cream PDF says 19 herbs, the pack says 13: which is right?

**B. Things Krish said he will send**
6. Video links (YouTube / Shorts / .mp4), with the product each belongs to.
7. The 11 COMBO prices.
8. Nasal Inhaler photo.
9. PDFs for the 13 products without a presentation (Aloy Care Soap, Calcyvilla Tablets, Nasal Inhaler, Platigem Syrup,
   Platigem Tablets, Rome Capsules, Rome Oil, VedaCold-CV 675, Zymovilla Syrup, Zymovilla Tablets, and the Platigen,
   Rome and ZymoVilla COMBOs).
10. Grievance Officer name + designation (blank on the 3 policy pages).

**C. Waiting for Krish's talk with his manager / MD (do not build until he says)**
11. ArthoVilla duplicates: **keep both listings for now** (24 Nov); he will discuss with MD sir.
12. Pack discounts (percentages, scope, "any 3 items" vs "3 of the same").
13. Real review app (e.g. Judge.me).
14. Cleaner product titles in admin (26 have emoji).
15. Per-product benefits and ingredients (needs content).
16. Legal details block: net quantity, marketer address, best-before (needs content).
17. Collection page filters + search results with photos.
18. Homepage certifications: 4 or 6 cards instead of 5.

**D. Krish, in Shopify admin**
19. Create the FAQ page (title "FAQ", template `faq`, handle `faq`); `/pages/faq` is still 404 (checked 24 Nov).
20. Currency format `₹{{amount}}` (Settings → General); still "Rs." (checked 24 Nov).
21. Upload the combo photos (Rome combo, ArthoVilla combo: still 0 images).
22. Create the Dev Dashboard app for Admin API access (unblocks the MRP rollout: 22 of 23 prices still old).

**E. Claude, once the above arrives**
23. Videos and PDFs (preview → OK → live). MRP rollout + combo prices once API access exists. Catalog clean-up.
24. Ads plan (agenda B) after the claims and policy items are settled.

### Krish's decisions on 24 Nov
- WhatsApp +91-9227928075 is **correct**, keep it. CLOSED.
- Pregone Capsule and Suman Mega Capsule are **not sold online. Never add them in Shopify.** CLOSED.
- Old previews #189552132270 and #188801745070 **deleted**. Themes now: live #151479124142, BACKUP #188802629806,
  preview "Preview 2026-11-24 (Claude)" #190033166510 (current), "Dwell" #150458564782.
- fenny.pptx → PDF: done, trade line removed, **LIVE**. CLOSED.
- Remove the "channel margin" line from Saheli Cream too: done on preview (A1).

### Krish's asks on 24 Nov (for the read-back)
1. Get the last session's context and be ready for huge changes: done; the list of changes is not received yet.
2. Tell him what's pending: done (list above).
3. Keep the WhatsApp number, keep both ArthoVilla listings, convert Fenny, never add Pregone/Suman, delete the old
   previews: done.
4. Remove the trade line: done (Fenny live, Saheli Cream on preview). Push Fenny live: done.
5. Update git and SESSION-CONTEXT.md, end the session: done.

**Tools that worked today:** the Shopify CLI was still logged in. `/cart/add.js` then `/cart/shipping_rates.json` (zip,
country, province) reads the real shipping rate without checkout. PowerPoint COM exports pptx → PDF. PyMuPDF (scratch
venv) deletes text from a PDF. curl gets 429 on product pages; headless Chrome `--dump-dom` works.

---

## 2026-11-13 handoff (older; superseded by the block above)

### 13 Nov list (superseded; do not show)
Everything built on 13 Nov is LIVE and on GitHub (`033cb20` + the docs commit). Nothing is waiting on Claude.

**A. Confirmations needed from Krish**
1. **WhatsApp number:** is +91-9227928075 on WhatsApp? The "Order or ask on WhatsApp" row on every product page
   sends customers there. If not: give the right number, or say hide the row.
2. **₹75 shipping rate:** has it been added in admin (Settings → Shipping and delivery)? The cart says ₹75 below ₹400;
   checkout charged ₹0 when last known. Claude could not see it without a full address at checkout.
3. **ArthoVilla duplicates:** the old oil listing has the 60ml size (₹224) that the new one lacks. Add 60ml to the new
   listing first, or just set the old one to Draft? Should the old syrup listing (1 photo) go too?
4. **fenny.pptx → PDF:** OK to convert it for the Fenny Syrup presentation?
5. **Pregone Capsule and Suman Mega Capsule:** create them as products?
6. **OK to delete the two preview themes** (#189552132270 and #188801745070)? Not while videos still need testing.

**B. Things Krish said he will send**
7. Video links (YouTube / Shorts / .mp4), with the product each belongs to.
8. The 11 COMBO prices.
9. Nasal Inhaler photo.
10. PDFs for the 14 products without a presentation.
11. Grievance Officer name + designation (blank on the 3 policy pages).

**C. Waiting for Krish's talk with his manager (do not build until he says)**
12. Pack discounts (cheaper per unit for 3+ / 5+): percentages, scope, "any 3 items" vs "3 of the same".
13. Real review app (e.g. Judge.me).
14. Cleaner product titles in admin (no emoji, shorter).
15. Per-product benefits and ingredients (needs content).
16. Legal details block: net quantity, marketer address, best-before (needs content).
17. Collection page filters + search results with photos.
18. Homepage certifications: 4 or 6 cards instead of 5.

**D. Krish, in Shopify admin**
19. Create the FAQ page (title "FAQ", template `faq`, handle `faq`); `/pages/faq` is still 404.
20. Currency format `₹{{amount}}` (Settings → General); checkout/emails still say "Rs.".
21. Upload the combo photos (Rome combo, ArthoVilla combo: 0 images).
22. Create the Dev Dashboard app for Admin API access (unblocks the MRP rollout: 22 prices still old).

**E. Claude, once the above arrives**
- Plug in videos (preview → OK → live). Add PDFs. MRP rollout + combo prices once API access exists. Catalog clean-up.
- Ads plan (agenda B) after the claims and policy items are settled.


**State:** the rebuilt product page + bug fixes are **LIVE** (pushed 13 Nov afternoon, verified on live, committed and
pushed to GitHub). Krish's decisions that day: go live, ingredient cards OFF, claims softened on the product page.
Full list, test results and revert: `../CHANGES-2026-11-13.md`.

**Round 2, 13 Nov afternoon — LIVE and committed:** Krish said "do 5, 6, 8" (cart drawer tidy-up, homepage photo
sizes, WhatsApp row on product pages), then "do it". Details and revert: "Round 2" of `../CHANGES-2026-11-13.md`.
**Still to confirm with Krish: is +91-9227928075 on WhatsApp?** (the row uses the store phone).
The other suggestions (review app, titles, per-product benefits, legal block, filters, certifications, pack discounts)
are waiting until Krish has talked to his manager.

**Krish said (13 Nov):** he will share the video links, and provide "the rest" after lunch.

**Next:**
1. Add Krish's video links to `snippets/product-video-data.liquid` (one `when '<handle>'` per product), test on the
   preview theme, get his OK, push live.
2. Tax-on-top-of-MRP at checkout: fixed by Krish and verified on 13 Nov (₹280 → ₹280, tax included).
3. When the links arrive, check each is YouTube/Shorts or a direct .mp4 (Instagram reel links can't be embedded).
4. Decided 13 Nov: ingredient cards OFF, claims softened on the product page (done in the files). Still to ask:
   a real review app (Judge.me)? and which of the other design suggestions to build.
5. Still open from before: ₹75 shipping rate in admin, FAQ page, ArthoVilla duplicates (60ml question), combo prices,
   Nasal Inhaler photo, 14 PDFs, Grievance Officer, Dev Dashboard app, delete preview #188801745070.

### Krish's asks on 13 Nov, morning session (for the read-back)
1. Get context and be ready: done.
2. Fix mobile glitches + make the product page better (spacing, structure, readability): done, LIVE.
3. Make the page ready for per-product videos he will provide: done (video row + `product-video-data.liquid`). **Links pending from Krish.**
4. Suggest structural / design / UI changes: 12 suggestions listed (summary further down). He said yes to turning
   the ingredient cards off and softening claims: done, LIVE. The other suggestions are not decided.
5. Find out what changed "today" and who did it: nothing changed; false alarm from the product feed timestamp.
6. Save the changes to the context file: done.
7. Commit to git and push everything live: done (commit `5df5650` + the follow-up docs commit).
8. Pack discounts (cheaper per unit when buying more): **on hold, Krish wants to discuss first.**
9. Check his Taxes and duties change: confirmed fixed (₹280 → ₹280 at checkout).
10. After lunch: Krish shares the video links and "the rest" (combo prices, Nasal Inhaler photo, PDFs, Grievance
    Officer, ArthoVilla duplicate decision, ₹75 shipping rate in admin, FAQ page).

**"Today's changes" false alarm (13 Nov):** `updated_at` in the public products.json is the time the file was
generated, not an edit time (it moves with every fetch). Don't use it to detect edits; compare prices/images/theme files.

**Design suggestions given to Krish on 13 Nov** (not built yet): homepage hero product images are 2,600px PNGs;
cart drawer shows the long emoji titles and "₹1400.00"; clean product titles in admin; per-product benefits/ingredients
via metafields; real reviews app; legal-metrology block (net qty, marketer address, best-before); WhatsApp order button;
collection filters; bundle discounts on packs; search with product photos.

**Tools:** `cdp-shot.mjs` (session scratchpad; recreate if needed) now takes `EVAL="<js>"` and `WAIT=<ms>` env vars to
click things before the screenshot, and prints elements wider than the viewport. Add `&pb=0` to hide the preview bar.

---

## START HERE — 2026-11-12 (older; superseded by the block above)

**Standing rule (Krish, 2026-11-11):** when Krish says we're ending the session, read back EVERY to-do he
mentioned during the session (done and pending) before writing the handoff here.

**Done 2026-11-11 afternoon (LIVE):** presentation links fixed for all 66 products, combos show both PDFs,
₹75 shipping below ₹400 shown on the cart / Shipping Policy / FAQ. Details + revert: `../CHANGES-2026-11-11.md`.

**Krish said he'll bring tomorrow:** Nasal Inhaler photo, PDFs for the products without a presentation,
the 11 COMBO prices. Ask for the rest of "Content Krish must supply" too.

**Tomorrow's order:**
1. Ask Krish whether he set the ₹75 rate in admin (Settings → Shipping and delivery). Until he does, the
   cart page says ₹75 but checkout charges ₹0. Test a <₹400 cart at checkout once he has.
2. ArthoVilla oil duplicate: Krish said "keep the latest listing", but the OLD one (id 8940281299118, Dec 2025)
   has two variants, 60ml ₹224 + 100ml ₹336; the latest (9036373393582, Mar 2026, 6 photos) has one ₹336 option.
   Removing the old one drops the 60ml size. Asked Krish: add a 60ml variant to the new one first, or just
   set the old one to Draft? Also asked whether the old ArthoVilla SYRUP listing (8940287459502, 1 photo)
   should go too (the newer 9036373557422 has 5 photos). Removal is admin-only (no API token).
3. **Mobile product-page bug found today (pre-existing, also on live):** at 390px the product gallery /
   info column is 500px wide and clipped by overflow, so the right edge of the photo, the Add to Cart and
   the trust icons are cut off. Fix first in agenda A.
4. Upload whatever Krish brings (PDFs → `assets/` + add to `snippets/product-pdf-url.liquid`; combo prices →
   admin or API).
5. Agenda A (product page redesign) below.

**Tools:** the Shopify CLI was logged in all day 2026-11-11. curl gets HTTP 429 from this IP after a few
dozen requests (collection pages 429 even on the first curl). Use headless Chrome instead:
`chrome --headless=new --dump-dom --user-data-dir=<tmp>`. Run 3 in parallel with separate profiles to
crawl all 66 products in about 3 minutes. The CDP screenshot script `cdp-shot.mjs` lives in the session
scratchpad; recreate it if needed (`Emulation.setDeviceMetricsOverride`; supports `url1||url2` navigation
so `/cart/add?id=<variant>` can fill a cart first).

### Older handoff (21 Oct), still valid for the agenda and the pending list
When Krish says **"get yesterday's context"**:
1. Report the **READ FIRST — OPEN PRICING ISSUES** block below first (standing instruction).
2. Summarise the last session: policy pages + full design refresh went **live**, and the pack-price,
   VedaCold ₹180 and fake-star bugs were fixed. The file-by-file list and revert steps are in
   `../CHANGES-2026-10-21.md`; the backup theme is #188802629806.
3. Check the live state:
   - Have the 4 admin pages been created? Check `/pages/terms-and-conditions` etc.
   - Have the combo photos been uploaded? Check the `images` count in products.json.
   - Report what's done, what's left and what's next.
4. Shopify CLI login will have expired. Run `shopify theme list --store prm-herbovilla.myshopify.com`
   at the END of a turn and hand Krish the device code (codes expire in ~10 min).

**Agenda for the session**
- **A. Product page redesign.** Plan from the 21 Oct design review:
  - Sticky Add-to-cart bar on mobile (today it sits ~2,000px down).
  - Short title (reuse `product-short-title`) and a 1-line breadcrumb.
  - Product-specific benefits, replacing the global "Key Benefits" box that repeats the claim pills on all 66 products.
  - A real review app (e.g. Judge.me) instead of the localStorage reviews only the reviewer can see.
  - "Download Presentation" as a small link instead of a third big button.
  - Legal-metrology info block: manufacturer/marketer + address, country of origin, net qty, MRP incl. taxes, best-before, customer care.
  - Main price font.
  - Tone down "No Side Effects" / "Clinically Tested" / "Others: side effects" comparison claims.
  - 5 Liquid syntax errors pre-exist in `snippets/product-ingredients-data.liquid`.
- **B. Ads plan.** Prerequisites first:
  - Policy pages live (the 4 pages created).
  - Shopify "Google & YouTube" app (GA4, conversions, Merchant Center feed).
  - "Facebook & Instagram" app (Pixel + Conversions API).
  - Emoji-free product titles for the Shopping feed.
  - Claim compliance (Drugs & Magic Remedies Act / ASCI).
  - Then campaigns, budget and targeting.

**Pending to-dos (Krish asked for the last two to stay at the end)**
1. Create the admin pages:
   - Terms & Conditions → template `terms-of-service`, handle `terms-and-conditions`
   - Returns, Refund & Exchange Policy → `refund-policy`, `returns-refund-exchange`
   - Shipping Policy → `shipping-policy`, `shipping-policy`
   - Ayurvedic Herb Glossary → `herb-glossary`, `ayurvedic-herb-glossary`
2. Combo photos, if not uploaded yet. The files are ready in `C:\Users\sonik\Desktop\Everything\last prm update\upload-to-shopify\`:
   - ArthoVilla Oil & Syrup COMBO (2 photos), admin product 9125503271086
   - Rome Oil & Capsules COMBO (5 photos), admin product 9125503860910
3. Settings → General → currency format `₹{{amount}}` (checkout/emails still say "Rs.").
4. Admin API access: create an app in the Shopify **Dev Dashboard** (client-credentials grant, 24h
   tokens; legacy "Develop apps" was retired 2026-01-01). That unblocks:
   - the MRP rollout (22 prices)
   - product photos, page creation and catalog clean-up done by Claude
   `update-prices.py` and `populate-collections.py` need updating for client-credentials tokens.
5. MRP rollout plus COMBO listing prices (Krish still owes the combo numbers).
6. Catalog clean-up:
   - 6 listings whose handle and title name different products
   - Saheli Syrup SKU `PRM HARRY-1  SYRUP`
   - Pynil Capsules listing titled as a combo
   - two listings both titled "Harry Family Herbal Tonic"
   - emoji / 136-character titles
   - FAQ page (template exists, page missing)
7. Shipping decision: checkout charges ₹0 on every order, while the site says "free above ₹400".
8. Delete the preview theme "Policy pages preview (Claude)" #188801745070. Keep BACKUP #188802629806
   until Krish is happy with the redesign.
9. ⚑ **Grievance Officer name + designation**, required on the policy pages. Fill it in the theme
   editor (Terms / Returns / Shipping page sections → "Grievance Officer name") or give it to Claude.
10. ⚑ **Nasal Inhaler product photo**, still missing. Admin product 9096910471342.

---

## ⚠️ READ FIRST — OPEN PRICING ISSUES

> Krish's standing instruction (2026-08-07): **report this section first, before anything else**,
> at the start of every session. Pricing errors cost money on every order.

> **Current status (re-checked in admin 21 Dec):** see the Pricing table at the top of the ★ list ("START HERE — after
> 2026-12-21"). It supersedes the older details below: no ₹0 products, shipping ₹75/free ≥₹400 live, Dermo Neem ₹120,
> MRP rollout still not applied, combo prices unchanged. Admin writes are now possible through the Shopify connector
> (with Krish's OK), so the "Develop apps / shpat_ token" unblock steps below are obsolete.

### 2026-11-13 — checkout tax on top of MRP: FIXED the same day
- **FIXED by Krish in admin (13 Nov afternoon), verified:** 1 × Harry Capsules ₹280 → checkout Total ₹280.00,
  "Including ₹23.12 in taxes". The original finding is kept below for reference.
- **Pack discounts (5% for 3+, etc.): ON HOLD.** Krish wants to discuss it first; do not build or propose again unasked.
- **Checkout shows "Estimated taxes" of ~9% on top of the listed price** (1 × Harry Capsules ₹280 → total ₹305.20
  before shipping; seen at the Information step with no address entered). The site says "inclusive of all taxes".
  Admin fix (Krish): Settings → Taxes and duties → "Include sales tax in product price and shipping rate".
  Not yet confirmed what a customer with a full Indian address is finally charged; re-test after the setting changes.

### Status re-verified against the live store on 2026-10-21
- ✅ **FIXED LIVE 2026-10-21 (items below marked FIXED):** combo-pack prices, VedaCold ₹180, 5-star display.
- **FIXED — combo-pack selector showed wrong prices on ALL 66 product pages.** Someone set the
  live `templates/product.json` combo blocks (via admin theme editor) to Pack of 3 = ₹213
  (MRP ₹243) and Pack of 5 = ₹355 (MRP ₹410). `selectCombo()` only changes the displayed text +
  quantity, so checkout charges qty × unit price (Harry Capsules: shows ₹213, charges ₹840).
  Fix = local commit `418355e` (auto-calc). Live `product.json` differs from HEAD by ~95 lines and
  `product-template.liquid` by ~47 → pull + diff before pushing, don't blind-push.
- **FIXED — homepage VedaCold section hardcoded `₹180`** (now reads the live product price) (`sections/vedacold-featured.liquid`
  line ~131) while the product sells at ₹220 (₹240 after MRP rollout). Should read the product price.
- **FIXED — product page always rendered 5 filled stars next to "(0 reviews)"** (now "No reviews yet" unless review blocks exist)
  (`sections/product-template.liquid` ~line 569 loops 5 filled SVGs unconditionally).
- **Shipping: DECIDED 2026-11-11.** ₹75 below ₹400, free at ₹400+. The theme shows it (cart, Shipping
  Policy, FAQ), but checkout still charges ₹0 until Krish adds the rate in admin → Shipping and delivery.
- **MRP rollout still NOT applied** — 22 of 23 confident rows still at old prices.
  **The unblock steps below are outdated:** Shopify retired creating "Develop apps" legacy custom
  apps in admin on 2026-01-01. New route = app in the Dev Dashboard + client-credentials grant
  (tokens expire after 24h). `update-prices.py` / `populate-collections.py` need updating for that.
- **₹0 products: FIXED** in admin since August (ArthoVilla combo ₹239, Rome combo ₹374, Inhaler
  ₹116, Platigem Tablets ₹350, Stenovilla Tablets ₹265) — but Rome combo, ArthoVilla combo and
  the Nasal Inhaler still have **no product images**.
- Combos (section 2), Pregone/Suman, Pynil Capsules listing, handle/title swaps, Saheli SKU:
  all unchanged. Two different listings are both titled "Harry Family Herbal Tonic" (450ml ×1
  ₹257 and 225ml ×2 ₹280).

### 1. NEW MRP rollout is NOT applied to the live store yet
`price-mapping.json` + `update-prices.py` are ready and validated (25 rows, 0 unresolved), but
**blocked on a Shopify Admin API token**. Nothing has been written to product prices.

To unblock: Shopify admin → Settings → Apps and sales channels → Develop apps → create app,
scopes `read_products` + `write_products` → install → copy `shpat_...` token, then:
```powershell
$env:SHOPIFY_ADMIN_TOKEN="shpat_xxxxxxxxxx"
cd "C:\Users\sonik\Desktop\New\last prm update\HerboVilla Shopify"
python update-prices.py            # dry run — writes nothing
python update-prices.py --apply    # applies, after writing a rollback backup
```
22 prices go up (e.g. ICEE 224→240, Vedacold 220→240, soaps 144→162, Pynil Ointment 168→200),
1 goes down (Dermo Neem 144→120, confirmed correct by Krish).

### 2. ~11 COMBO listings will be UNDERPRICED once the rollout runs
They're priced off their components and are **not** in the MRP sheet. Krish still owes numbers:

| Combo listing | Current |
|---|---|
| Platigen Syrup & Tablets COMBO | ₹570 |
| Cofula & Vedacold COMBO | ₹293 |
| Pynil Ointment & Capsules COMBO | ₹252 |
| Harry Syrup & Tablets COMBO | ₹280 |
| ZymoVilla Syrup & Tablets COMBO | ₹280 |
| Dermovilla Syrup & Tablets | ₹280 |
| Prolax Tablets & Syrup COMBO | ₹160 |
| Saheli Soap & Cream COMBO | ₹156 |
| Hair Marshal & Prolice Oil COMBO | ₹140 |
| ArthoVilla Oil & Syrup COMBO | ₹0 ⚠️ |
| Rome Oil & Capsules COMBO | ₹0 ⚠️ |

### 3. Products priced ₹0 on the live store (sellable for free)
- `ArthoVilla Oil & Syrup COMBO` — ₹0
- `Rome Oil & Capsules COMBO` — ₹0
- `PRM Ayurvedic Nasal Inhaler (pack of 4)` — ₹0
- `PRM Platigem Tablets` — ₹0
- `Stenovilla Herbal Tablets for Kidney Stones (Pack of 2)` — ₹0

### 4. Skipped / unresolved from the MRP sheet
- **PYNIL CAPSULES 30cap** — sheet says ₹210 (pack of 2 = ₹420) but the listing sits at ₹168
  (the *ointment's* price) and its live title reads "Pynil Piles Care Combo", not capsules.
  Krish chose to skip until the listing itself is fixed.
- **(Closed 24 Nov: not sold online, never add.)** **PREGONE CAPSULE** (12cap, ₹140) and **SUMAN MEGA CAPSULE** (6cap, ₹210) — in the sheet,
  no matching product among the 66 live listings. Need creating in admin.
- **Duplicate ArthoVilla oil listing** — "Arthovilla Ayurvedic Joint & Muscle Relief Oil" (₹336)
  looks like a second copy of the 100ml pack-of-2. Left untouched; either reprice to ₹360 or
  delete the duplicate.

### 5. Store data hygiene (handle/title swaps — not pricing, but confusing)
- handle `prm-prince-mouth-gel-...` → title says "Prince Mouth **Liquid**" (pack of 4)
- handle `prm-prince-mouth-liquid-...` → title says "Prince Mouth **Gel**" (pack of 3)
- handle `prm-steno-villa-...-syrup-...` → title says "Stenovilla Herbal **Tablets**"
- handle `prm-steno-villa-...-tablet-...` → title says "Stenovilla Kidney Care **Syrup**"
- handle `prm-dermo-villa-herbal-syrup-200ml-...` → title says "Dermovilla Herbal **Soap**"
- handle `prm-prolax-...-syrup-170ml-...` → title is raw copy: "Chronic Constipation Poor bowel movement…"
- Saheli Syrup listing carries SKU `PRM HARRY-1 SYRUP`

---

## Session 2026-11-11 (afternoon) — presentations fixed, combo PDFs, ₹75 shipping (LIVE)

Krish: "do the things u don't need anything from me … update everything u can, we do rest tmrw".
Full file list, before/after table and revert steps: `../CHANGES-2026-11-11.md`.

### Krish's decisions
- Saheli Anti-Acne Soap = the same product as `saheli soap.pdf`.
- Combos: show **both** component PDFs, as separate buttons.
- Shipping: **₹75 below ₹400**, free at ₹400+. "It's not working" = checkout charges ₹0. That's the admin
  shipping-rate setting, not the theme, so Krish has to set it (steps in CHANGES).
- ArthoVilla oil: "keep the latest listing" (see START HERE #2: the old one has a 60ml variant, so waiting on Krish).

### Done (pushed live, verified)
- `snippets/product-pdf-url.liquid` rewritten: title-first matching, earliest brand + earliest form word,
  explicit no-PDF brands, combos by handle. All 66 products crawled on the preview and spot-checked on live.
  Two bugs caught by the crawl before going live: the ingredient "kesar" in Rome Oil's title picked the Kesar
  Baby Soap PDF, and "j**oint**" matched "oint" (ointment).
- Lesson: a one-line `comment … endcomment` inside `{% liquid %}` is a syntax error. The CLI "push with errors"
  silently keeps the old file, so always check the push output for `error`.
- `sections/product-template.liquid`: one button per PDF, with labels on combos.
- Theme setting "Shipping fee below the threshold" (75). The cart page shows Shipping ₹75 and includes it in the
  Total; cart prices are in ₹ instead of "Rs.". Shipping Policy and FAQ say ₹75.
- The 5 Liquid syntax errors in `product-ingredients-data.liquid` are fixed locally (synced from live; live was
  fine and the snippet is unused).
- Preview theme "Preview 2026-11-11 (Claude)" **#189552132270** kept for now. Delete it together with
  #188801745070 once Krish says yes.

### Still pending (full list)
- **Krish in admin:**
  - set the ₹75 shipping rate
  - create the FAQ page (template `faq`, handle `faq`; the content is ready)
  - decide on the ArthoVilla duplicates
  - currency format `₹{{amount}}`
  - upload the combo photos
  - create the Dev Dashboard app
  - OK to delete the 2 preview themes
- **Krish to send:**
  - Nasal Inhaler photo
  - PDFs for the 14 products without one (list below)
  - the 11 COMBO prices
  - Grievance Officer name + designation
  - OK for fenny.pptx → PDF
  - Pregone / Suman: create them as products?
- **Then:**
  - MRP rollout
  - catalog clean-up
  - mobile product-page overflow fix + agenda A
  - agenda B (ads)

### Krish's asks this session (for the end-of-session read-back)
1. Get the previous context and be ready: done.
2. Recall the Oct 21–22 session: done.
3. List what we need to do now: done.
4. Do everything that doesn't need his input: presentations ✅, combo PDFs ✅, ₹75 shipping (theme side) ✅,
   Liquid errors ✅, ArthoVilla (waiting on the 60ml question; admin only).
5. Write the pending list again: done.
6. Update everything possible live: done (8 files).
7. Add the session to SESSION-CONTEXT.md and push everything to GitHub: done (this entry + commit).
8. Tomorrow: Nasal Inhaler image, PDFs for the 14 products, the 11 combo prices.

---

## Session 2026-11-11 (morning) — live audit: pages + product presentations

Nothing was pushed or changed on the store. Git was clean at `7cdc04e`.

### Live state checked
- Pricing: unchanged. The MRP rollout is still not applied (ICEE ₹224, Dermo Neem ₹144). No ₹0 products.
- Done by Krish since 21 Oct: all 4 admin pages created (Terms, Returns, Shipping, Herb Glossary); the
  footer legal links now show.
- Still missing: photos for the Rome combo, the ArthoVilla combo and the Nasal Inhaler (0 images each).
- Themes: live #151479124142, BACKUP #188802629806, the preview "Policy pages preview (Claude)"
  #188801745070 still exists (delete only after Krish says yes), plus an old unpublished "Dwell" #150458564782.

### Pages
| Page | Result |
|---|---|
| Terms / Returns / Shipping | ✅ Live, every section, no Liquid errors |
| Herb Glossary, Privacy, About, Contact (form), Blog (10 posts), Home, Cart, Search | ✅ OK |
| `/pages/faq` | ❌ 404, the page was never created (template `faq` exists) |
| Grievance Officer on the 3 policy pages | ❌ name and designation blank (email + phone show) |
| `/collections/all`, `/best-sellers`, `/new-arrivals` | ⚠️ not verified (HTTP 429) |

### Product presentations (`snippets/product-pdf-url.liquid`; the live copy is identical to the local one)
- All 43 PDF files in `assets/` open (`%PDF`, served from `cdn/shop/t/7/assets/`).
- Products without a PDF show a disabled "Presentation Coming Soon" button (`show_download_placeholder: true`).
- **No PDF (14):**
  - Aloy Care Soap
  - Calcyvilla Tablets
  - Fenny Syrup (only `presentation pdfs/fenny.pptx` exists, so convert it to PDF once Krish OKs that)
  - Nasal Inhaler
  - Platigem Syrup, Platigem Tablets
  - Rome Capsules, Rome Oil
  - VedaCold-CV 675
  - Zymovilla Syrup, Zymovilla Tablets
  - the Platigen, Rome and ZymoVilla COMBOs
- **Wrong PDF (8), caused by the handle/title swaps and the fuzzy fallback matching:**

| Product (live title) | Opens now | Should open |
|---|---|---|
| Dermovilla Herbal **Soap** (handle `...dermo-villa-herbal-syrup...`) | dermo-syrup | dermo-soap |
| Stenovilla **Tablets** (handle `...stone-care-syrup...`) | stenovilla-syrup | stenovilla-tabs |
| Stenovilla **Syrup** (handle `...stone-care-tablet...`) | stenovilla-tabs | stenovilla-syrup |
| Prince Mouth **Gel** (handle `...mouth-liquid...`) | prince-mouth-liquid | prince-mouth-gel |
| Prince Mouth **Liquid** (handle `...mouth-gel...`) | prince-mouth-gel | prince-mouth-liquid |
| Harry Herbs & Protein **Powder** | harry-syrup | harry-powder |
| Lee Liver Care **Capsules** | lee-syrup | lee-caps |
| Saheli **Anti-Acne Soap** | saheli-syrup | saheli-soap (confirm with Krish that it's the same product) |

- COMBO listings open only one component's PDF.
- Unused PDFs (no matching listing): castrowin-softgel, icee-caps, icee-rd-caps, aahaa-gel.
- Scratch tools used for these checks (session scratchpad; recreate if needed): `check_pdfs.py`, `map_pdfs.py`,
  `check_pages.py`. Python's CA store on this PC rejects the site's Let's Encrypt certificate (the certificate
  itself is valid until 2027-01-22), so use curl. Throttle to about 1 request every 2 s to avoid 429s.

### Content Krish must supply
1. Grievance Officer name + designation (legal requirement).
2. PDFs for the 14 products without a presentation above.
3. OK to convert `fenny.pptx` → PDF.
4. Is Saheli Anti-Acne Soap the same product as `saheli soap.pdf`?
5. Combos: one PDF per component, or a single combo PDF?
6. Prices for the ~11 COMBO listings.
7. Shipping decision: ₹0 always, or free above ₹400.
8. FAQ content, or an OK for Claude to draft it.
9. Nasal Inhaler photo.
10. Pregone + Suman Mega Capsule: create them as products?
11. The duplicate ArthoVilla oil listing: delete it, or reprice it to ₹360?

### Krish's asks this session (for the end-of-session read-back)
1. Read back all session to-dos when the session ends (standing rule).
2. Check that all pages show completely: done (see above).
3. List products whose presentation is missing or won't open: done (see above).
4. Give a final to-do list + the content list: done.
5. Save context for after lunch: done (this entry).

---

## Session 2026-10-21 — Policy pages (Terms / Returns / Shipping) rebuilt + footer legal links + design review

### Found on live
- `/pages/terms-of-service`, `/pages/refund-policy`, `/pages/shipping-policy`, `/pages/faq` and
  `/policies/terms-of-service|refund-policy|shipping-policy` all **404**; only
  `/policies/privacy-policy` exists (Shopify-generated, July 2026). The footer linked to all four.
- Policy CSS lived only inside `shipping-policy.liquid`, so Terms/Refund would have rendered unstyled.

### Built (local + preview theme; NOT on live yet)
- New snippets: `policy-page-assets` (shared CSS/JS, mirrors Contact page tokens), `policy-icon`,
  `policy-url` (resolves a policy URL from candidate page handles → falls back to Shopify policy →
  outputs nothing if neither exists), `policy-link`, `policy-help`, `policy-grievance`,
  `policy-related`.
- `sections/terms-of-service.liquid` → **Terms & Conditions** (17 sections; Indian Ayurvedic
  medical disclaimer replacing the US "supplements" wording; Razorpay; NimbusPost; reviews; IP;
  liability; DPDP Act; Bhavnagar jurisdiction; Grievance Officer per Consumer Protection
  (E-Commerce) Rules 2020).
- `sections/refund-policy.liquid` → **Returns, Refund & Exchange Policy** (48h reporting for
  damaged/wrong/missing/expired; <3 months shelf-life = replace; 7-day sealed change-of-mind returns,
  customer pays return shipping; Razorpay refund-credit table UPI 2–7 / cards 5–10 / netbanking
  2–10 / wallets 0–3 business days; COD refunds to UPI/bank; exchanges; free cancellation before
  dispatch; late-delivery refund right). Tables stack into cards ≤576px.
- `sections/shipping-policy.liquid` rebuilt on the same design; removed the unverified "₹50 below
  ₹400" claim (checkout charges ₹0); hours 10–7; "Track on NimbusPost" →
  `https://ship.nimbuspost.com/tracking`.
- `sections/footer.liquid`: legal row now Terms & Conditions · Returns, Refund & Exchange ·
  Shipping Policy · Privacy Policy, each resolved via `policy-url` and **hidden until its page
  exists**.
- `assets/theme.css`: appended `body .shopify-policy__*` block so Shopify's built-in Privacy
  page matches.
- Section settings on each policy template: legal name (default "PRM & Company"), Grievance
  Officer name/designation/email/phone (name still blank — **Krish to supply**).
- `shopify theme check`: 0 offenses in changed files (110 pre-existing elsewhere, incl. 5
  LiquidHTMLSyntaxError in `snippets/product-ingredients-data.liquid`).

### Deploy state
- Live files were identical to git HEAD before the change (footer, theme.css, 3 sections; page
  templates differ only by Shopify's auto-generated header comment) → safe to push as-is.
- Verified on unpublished duplicate **"Policy pages preview (Claude)" #188801745070** via
  `/pages/contact?view=<template>&preview_theme_id=188801745070` — 0 Liquid errors, desktop +
  true-mobile (390px CDP emulation) screenshots OK.
- First live-push attempt was blocked by the Claude Code permission classifier; after Krish said
  "ok do all", everything (policy pages + design refresh, 34 files) was pushed LIVE and verified.
- After live push, Krish creates 3 pages in admin (Online Store → Pages, empty content):
  "Terms & Conditions" → template `terms-of-service` (handle `terms-and-conditions`);
  "Returns, Refund & Exchange Policy" → `refund-policy` (`returns-refund-exchange`);
  "Shipping Policy" → `shipping-policy` (`shipping-policy`). Footer links appear automatically.
- Delete the preview theme once done: `shopify theme delete --theme 188801745070 --force`.

### Tooling notes
- Shopify CLI 3.92.1 (4.6.1 available). Device-code login codes expire in ~10 min; run login at
  the end of a turn. `theme duplicate` needs `--force` when non-interactive.
- Store redirects `prm-herbovilla.myshopify.com` → custom domain `prmherbovilla.com`.
- Headless screenshots: `chrome --screenshot` can't emulate phones (min window width) — use a CDP
  script with `Emulation.setDeviceMetricsOverride` (scratch tool `cdp-shot.mjs`) for 390px mobile.

### Design refresh — DONE and LIVE (2026-10-21, Krish: "ok do all")
Full file-by-file list + revert steps: **`../CHANGES-2026-10-21.md`** (repo root).
- **Backups:** Shopify theme "BACKUP before Claude changes 2026-10-21" **#188802629806** (publish it to
  revert everything) + local `../backups/live-theme-2026-10-21/` (99 files, gitignored).
- Hero rebuilt product-led (product pickers product_1..3 = Harry Capsules / Cofula / VedaCold), quali
  strip + claim cards removed; section order hero → bestsellers → certifications → shop-by-goal →
  vedacold → new arrivals → herbs → testimonials → newsletter.
- One product card everywhere (`snippets/product-card.liquid`, `.pcard` + `.prow` in theme.css):
  short title via `product-short-title`, ₹ via `inr-price`, Add button below image, mix-blend multiply
  on cream tiles; rows swipe on phones.
- Certifications light/compact; Shop-by-goal light cards with product photos; Herbs section has
  `layout: featured` (6 herb blocks, `herb-icon` illustrations) and the full lists moved to
  `templates/page.herb-glossary.json` (page must be created: handle `ayurvedic-herb-glossary`).
- Newsletter light card (+ optional offer badge / WhatsApp settings, blank = hidden); announcement
  bar rotates 3 messages ("Chemical-Free" removed); header "Cart" text link removed, All Products →
  `?sort_by=best-selling`; collection page: "All Products" title, concern chips, photographed
  products first, dead Filters button + list view removed; footer Visa/MC/RuPay logos (Razorpay →
  `shop.enabled_payment_types` is empty, so they're explicit), duplicate email + self-link removed.
- Mobile homepage 12,421px → ~7,700px; products visible on the first screen.
- Unused live-only files left untouched: `blocks/ai_gen_block_*.liquid` (4) and
  `sections/ai_gen_block_3ac1436.liquid` (created via Shopify AI in the editor, not referenced).

### Design review findings (2026-10-21) — for reference
Key findings: mobile shows no product until ~3,200px of scroll (hero + 4 stacked claim cards + 5
stacked certification cards); certifications shown twice (hero strip + green section); hero has
no product/lifestyle imagery; "Herbs & Their Uses" is a ~180-item text wall; two different product
card styles; "Rs. 220.00" money format vs "₹" elsewhere; long emoji/pipe product titles (median 136
chars, 26 with emoji) set in serif at small sizes; Add-to-cart overlays cover product images; no
sticky add-to-cart on mobile PDP; generic global "Key Benefits" duplicate the claim pills; some
packshots read "for the use of registered medical practitioner only".

---

## Session 2026-08-07 — NEW MRP pricing rollout (prepared, not applied) + auto-calculating combo packs

Krish supplied `NEW MRP (2).xls` (26 rows) and asked to update product pricing only.

### 1. Key finding — prices are admin data, not theme code
Product prices live in Shopify admin. The theme contains **no** product prices except the
`combo_pack` block defaults. So this was not a code edit — it needs the Admin REST API.

### 2. Pricing rule derived from the sheet
The sheet gives **per-unit MRP** plus Pack of 2/3/4/5 columns that are **exact multiples**
(zero pack discount). The store sells almost everything as multipacks, so:

> **new listing price = per-unit MRP × pack count in the product title/handle**

This matches how it was priced before (e.g. ICEE ₹224 = old MRP ₹112 × 2), confirming the rule.

### 3. Files created (in repo root, next to `populate-collections.py`)
- **`price-mapping.json`** — full Excel→store mapping: 23 `confident`, 1 `needs_decision`
  (Pynil Capsules, skipped), 2 `not_on_store`, plus a `knock_on_effects` section.
- **`update-prices.py`** — dry-run by default; `--apply` writes; timestamped backup written
  before every apply; `--rollback <backup.json>` restores. `--include-decisions` opts into
  the needs_decision rows.

Validated offline against live `products.json`: all 25 rows resolve, every handle + variant
matches, every recorded "current price" matches live. **0 unresolved.**

### 4. Krish's decisions this session
- **Dermo Neem Soap** → apply ₹120 (the only downward move; it's intentionally the cheap soap at MRP ₹60 vs ₹81)
- **Pynil Capsules** → skip (listing looks mispriced/mislabelled today)
- **Combo pack selector** → auto-calculate from product price
- **COMBO listings** → leave alone, flag only; Krish will send numbers later

### 5. Theme change — combo pack selector now auto-calculates (`sections/product-template.liquid`)
- Pack of N price is now `product.price × N`, rendered via the `money` filter
  (was hardcoded ₹500 / ₹750 applied globally to all 66 products)
- MRP + "% off" lines only render when a real `compare_at_price` exists — with the new
  zero-discount sheet they stay hidden instead of showing a fake "0% off"
- Block settings `price` / `mrp` are now **optional overrides** — blank = auto. Schema labels
  and `info` text updated to say so.
- `templates/product.json` — cleared the ₹500/₹750/₹600/₹1000 hardcodes to `""`, and turned
  **off** `best_value` on Pack of 5 (with no discount it claimed a saving that doesn't exist)

`shopify theme check`: product-template.liquid is clean (only pre-existing ImgWidthAndHeight
errors at rows 951/1033 and two HardcodedRoutes warnings). The 54 repo-wide errors are
pre-existing and live in other files — `product-pdf-url.liquid` and friends have malformed
`elsif X or (Y and Z)` conditionals that Liquid silently truncates. Worth a cleanup pass.

### 6. NOT pushed to Shopify
The theme change is local + committed only. Plan is to push it together with the price
rollout once the Admin token exists, so the storefront changes once, not twice.

### Carry-forward
See the **READ FIRST — OPEN PRICING ISSUES** block at the top of this file. That is the
first thing to report next session.

---

## Session 2026-05-27 — Product page major expansion, employee cleanup, description overhaul

Big session: restored theme after employee broke it via admin editor, then added major new product page sections.

### 1. Employee admin editor cleanup — full theme restore
- Employee had added a "product description section" on the homepage and extra sections below reviews on product page via Shopify admin theme editor
- Pushed all 32 local files back to live theme to overwrite: all templates, sections, snippets, config, layout, theme.css, theme.js

### 2. Combo Pack Selector (near Add to Cart) — `sections/product-template.liquid`
- **Radio-style cards**: Single (default, product price) / Pack of 3 / Pack of 5
- Each shows: combo price, M.R.P crossed out, % off badge
- "Best Value" green tag on the best deal
- Selecting a combo updates main price display + quantity automatically
- Schema block type `combo_pack` with settings: label, quantity, price, mrp, best_value
- Defaults in `product.json`: Pack of 3 (₹500, MRP ₹600) and Pack of 5 (₹750, MRP ₹1000, Best Value)

### 3. Video Testimonials section — "Real Users, Real Results"
- 4 vertical reel-style video cards (9:16 aspect ratio, Instagram-like) + 1 optional YouTube product video
- Videos autoplay muted via YouTube embed; clicking opens original URL (opens app on mobile)
- Cream background card with green dashed border placeholders when no URL set
- Grid auto-adapts columns to match number of cards
- Schema: `video_testimonial` blocks (video_url + click_url) + section settings (youtube_product_url + youtube_click_url)
- Placed right after Description section, before Research-Backed Ingredients
- Currently shows 4 placeholder cards (no URLs filled yet — Krish needs to paste YouTube/Shorts URLs)

### 4. Research-Backed Ingredients section
- 4 detailed ingredient cards with: image placeholder, name, scientific name (italic), description, green research badge
- Defaults: Papaya Extract (Clinically Studied), Giloy (Ayurvedic Gold Standard), Tulsi (Traditional Medicine), Ashwagandha (Evidence-Based)
- Schema block type `research_ingredient` with image_picker, name, scientific_name, description, badge
- Admin can upload ingredient images and customize per product

### 5. Product Comparison table
- "Feature | Our Product | Others" green-header table
- Rows: Natural Ingredients, GMP Certified, Side Effects, Clinically Tested, State FDA Approved
- Green checkmarks for "Our Product", red crosses for "Others"
- Hardcoded brand-wide claims (same for all products)

### 6. Description section — complete visual overhaul
- **Cream background** (#FDF8F0) with rounded corners, padding — no more dead white space
- **JS auto-structuring**: detects h2/h3/h4 headings in product description HTML, wraps each heading+content group into white `.desc-block` cards with green borders
- **Two-column layout**: when exactly 2 heading groups exist (e.g., "Key Skin Benefits" + "Herbal Ingredients"), they're placed side-by-side
- **Ingredient lists**: lists with 4+ items auto-become 3-column pill grids
- **Styled RTE elements**: list items get green check icons + card backgrounds, tables get green headers + alternating rows, bold text highlighted, images get rounded corners
- **Product specs table**: white card with green heading accent
- **Benefits grid**: cleaner card styling

### 7. Sections removed (per Krish's request)
- Removed "Premium Ayurvedic Wellness" two-column showcase section
- Removed "Key Benefits" 4 circular icons section
- Removed "Key Ingredients" 3-card section (ingredient blocks still in schema for future use)

### 8. Schema additions to product-template
- New block types: `combo_pack`, `research_ingredient`, `video_testimonial`
- `ingredient` block got `image_picker` field added
- New section settings: `showcase_heading`, `showcase_text`, `youtube_product_url`, `youtube_click_url`

### 9. Krish's completed homework (confirmed this session)
- Razorpay: done
- Nimbus Post: done
- Collections: done
- 3lakh+ happy customers: done

### Files pushed this session
```
sections/product-template.liquid  (massive — combo packs, video testimonials, research ingredients, comparison table, description overhaul, all CSS/JS)
templates/product.json            (added combo_pack, research_ingredient, video_testimonial blocks)
templates/index.json              (restored from employee mess)
+ 30 other files restored in the initial cleanup push
```

### Product page section order (current)
1. Breadcrumbs
2. Main product grid (gallery + info + combo packs + add to cart + buy now + share + trust badges)
3. Description section (cream bg, auto-structured cards, specs table)
4. Video Testimonials ("Real Users, Real Results" — 4 reel placeholders)
5. Research-Backed Ingredients (4 cards)
6. Product Comparison table
7. You May Also Like (horizontal scroll)
8. Customer Reviews (admin blocks + localStorage + form)

### Carry-forward notes for next session
- **Video testimonials**: 4 placeholder cards visible — Krish needs to paste YouTube/Shorts URLs in theme editor (Product page → Video Testimonial blocks)
- **YouTube product video**: setting exists but empty — fill in theme editor → Product Template → settings → "YouTube Product Video URL"
- **Combo pack pricing**: currently set to generic ₹500/₹750 defaults — Krish should update per-product via theme editor (or create product-specific templates)
- **Research ingredient images**: all 4 cards show placeholder icons — upload images in theme editor blocks
- **Ingredient card images**: `image_picker` field added to ingredient block schema but no images uploaded yet
- **Description auto-structuring** depends on product descriptions having proper headings (h2/h3/h4) in the Shopify rich text editor — descriptions without headings will render as plain text in a cream card

---

## Session 2026-05-25 — Major product page rewrite, content corrections, cart fix

Massive session covering product page overhaul, About Us content corrections, AYUSH removal, and multiple homepage/navbar updates.

### 1. Doctor's Reviews — replaced fake with real testimonials (`templates/index.json`)
- Removed all 8 fake doctor testimonials
- Added 3 real PRM testimonials:
  - **Dr. Devang Patel** (Deesa, Gujarat) — Harry Capsules, Saheli Syrup, Prince Mouth Gel
  - **Vaidh Dr. B.L. Parik** (Jodhpur, Rajasthan) — Harry group, Liver Tonic, Rome group
  - **Vaidh Pankaj Kavre** (Amravati, Maharashtra) — Harry Capsules, Pynil Capsules, Cofula
- Fixed testimonial card CSS for equal-height cards (`assets/theme.css`)

### 2. Product Page — complete rewrite (`sections/product-template.liquid`)
- **Layout modelled after Vasu Store** (vasustore.com) structure
- Two-column grid: sticky image gallery + product info
- Feature pills: GMP Certified, Clinically Tested, No Side Effects, State FDA Approved
- Key Benefits box (2-column grid from section blocks)
- Quantity + Add to Cart + Buy Now + Download Presentation buttons
- Share buttons: WhatsApp, Facebook, Copy Link
- 4 trust badges: Free Shipping, Authentic, Secure Checkout, COD
- **Description section** (no tabs — clean single section with benefits grid + product specs table)
- **"You May Also Like"** horizontal scrollable carousel with left/right arrows (pulls from same collection, up to 8 products, each with Add to Cart)
- **Customer Reviews section**: rating summary bars, admin-controlled review blocks (only removable via Shopify admin), customer review form with image upload (up to 5 photos with preview), localStorage persistence
- White background (`#fff`) for entire product page
- White image borders (removed cream/pastel `#FDF8F0` tint)

### 3. AYUSH Certificate — removed from entire store
Replaced every "AYUSH" reference with "State FDA Approved" or removed entirely:
- Homepage certifications (index.json)
- Product page feature pills
- Hero qualification strip chips (removed AYUSH chip, replaced with "25+ Years / Trusted legacy")
- Footer cert badge
- Customer login trust badges
- Expert section, brand mission, certifications section defaults
- About Us templates (page.about-us.json, page.about.json, page.json)
- Qualifications strip preset

### 4. WHO-GMP — changed from "Facility" to "Products"
- "WHO-GMP Certified Facility" → "WHO-GMP Certified Products" everywhere
- Hero chip: "Certified facility" → "Certified Products"
- About Us achievement card, parent brand card, all template presets
- Qualifications strip preset

### 5. Business Hours — updated to 10:00 AM - 7:00 PM
Changed across: footer, contact page (display + schema default), page template, refund policy

### 6. About Us Page — major content batch
- **Hero text**: "serving 3 Lakh+ customers across 22+ states"
- **Hero card**: "3Lakh+ Customers" (was Healthcare Pros)
- **At a Glance subtitle**: "the people, the goal, and the efforts behind every HerboVilla bottle"
- **Removed "Production"** from caption → "QC · R&D · Field Force"
- **150+ Employees** → "150+ Team Members"
- **QC lab caption** → "QC & Formulation Research"
- **Herbs caption** → "Organic & A-Grade Herbs · 40+ Botanicals"
- **Parent brand paragraph**: "one of the largest player", removed "1 international market" suffix, updated HerboVilla paragraph ("manufactured at top GMP certified facilities ensuring pharmaceutical standards")
- **Removed Dhyey Soni/IIT-Delhi paragraph** entirely
- **Parent brand card**: "marketing / distribution", HerboVilla "marketed & distributed"
- **Why Choose section**: updated GMP text ("GMP-certified production plant sharing qualities goals as per pharmaceutical standards")
- **WHO-GMP achievement**: "WHO-GMP Certified Products / Since 2018 · Renewed continuously / Our products are being manufactured under..."
- **ISO 9001:2015**: "Certified 2023" added back
- **Removed "Nutraceuticals since 2018"** from FSSAI
- **Gujarat MSME**: "exporters" → "company"
- **Removed entire "3 Lakh+ Customers Served" milestone card**
- **Removed entire "In the Community" media section** (trade press, 25+ Years, Top-10, #1, 300+ stats)
- **Achievements grid**: changed from 4-column to 3-column (3x3 layout)
- **Removed "FDA / Regulatory approved" chip** from hero qualification strip

### 7. Homepage Changes
- **Hero "Pure Herbal" box**: "High Quality organic herbs" (removed "sourced from Himalayas")
- **Bestsellers section**: collection changed from `all` → `best-sellers`, limited to 8 products
- **New Arrivals section**: collection set to `new-arrivals`, button links to `/collections/new-arrivals`

### 8. Navbar — added Bestsellers & New Arrivals
- Desktop nav: Home · All Products · **Bestsellers** · **New Arrivals** · About Us · Blog · Contact · Cart
- Mobile menu: same additions
- Links: `/collections/best-sellers` and `/collections/new-arrivals`

### 9. Contact Page — background color matched to homepage (`#FDF8F0`)

### 10. Herbs & Uses — first herb font weight
- Removed bold (`font-weight: 600`) from the first herb in each category card
- All herbs now display at normal weight (`font-weight: 400`)

### 11. Cart Drawer — checkout button fix (`assets/theme.js`)
- **Bug**: when cart was empty on page load, the checkout footer HTML wasn't server-rendered. Adding a product via AJAX showed items but no Checkout button.
- **Fix**: JS `render()` now dynamically creates the footer (Subtotal + Checkout + tax note) if it doesn't exist in the DOM
- Cart drawer title now updates item count live ("Your Cart (N)")

### Files pushed this session
```
sections/product-template.liquid  (complete rewrite — multiple pushes)
sections/about-page.liquid        (major content batch — multiple pushes)
sections/hero.liquid               (AYUSH/FDA/WHO-GMP chip changes)
sections/header.liquid             (Bestsellers + New Arrivals nav links)
sections/footer.liquid             (hours + AYUSH removal)
sections/contact-page.liquid       (hours + background color)
sections/page-template.liquid      (hours)
sections/refund-policy.liquid      (hours)
sections/certifications.liquid     (AYUSH → State FDA)
sections/qualifications-strip.liquid (AYUSH → State FDA)
sections/customer-login.liquid     (AYUSH removal)
sections/expert-section.liquid     (AYUSH removal)
sections/brand-mission.liquid      (AYUSH removal)
sections/herbs-uses.liquid         (first herb font weight fix)
sections/testimonials.liquid       (no changes — CSS fix was in theme.css)
snippets/cart-drawer.liquid        (no changes — fix was in theme.js)
templates/index.json               (testimonials + bestsellers + new arrivals)
templates/page.about-us.json      (hero text + AYUSH removal)
templates/page.about.json         (hero text + AYUSH removal)
templates/page.json                (hero text + AYUSH removal)
assets/theme.css                   (testimonial card flex fix)
assets/theme.js                    (cart drawer checkout button fix)
```

### Carry-forward notes for next session
- **Bestsellers collection**: handle is `best-sellers` in theme code. If products don't show, verify the exact handle in Shopify Admin > Products > Collections > Best Sellers (check URL at bottom of page).
- **New Arrivals collection**: handle is `new-arrivals`. Same verification needed.
- **Policy pages** (Terms of Service, Shipping Policy, Refund Policy): already have full content with proper standard clauses — no changes needed this session.
- **Customer reviews**: stored in localStorage per product handle + admin blocks in theme editor. Admin reviews are permanent; customer-submitted reviews persist in browser only.
- **`social-proof-bar.liquid`** still has default "10,000+ Happy Customers" — hasn't been flagged yet.

---

## Session 2026-05-14 — Navbar cleanup, About Us overhaul, favicon

Big content + structural batch. All edits pushed live (push reported success each time).

### 1. Navbar — removed 3 collection links (`sections/header.liquid`)
- Removed `Child-Care`, `Skin-Care`, `Supplements` from both desktop nav and mobile menu
- Desktop nav is now: `Home · All Products · About Us · Blog · Contact · Cart`
- **Note for Krish:** the collection URLs (`/collections/child-care` etc.) still resolve because the collections still exist in Shopify admin. To fully remove them, go to Shopify admin → Products → Collections → delete (or unpublish) each one. Theme code cannot delete admin records.

### 2. Tata 1mg marketplace link
- `config/settings_data.json` + `config/settings_schema.json` default for `marketplace_tata1mg` → `https://www.1mg.com/marketer/prm-85731` (was search URL)
- Used in footer marketplace chip + contact-page marketplace chip via `settings.marketplace_tata1mg`

### 3. Favicon (`layout/theme.liquid`)
- Added fallback: if `settings.favicon` is blank, the site now uses `assets/herbovilla-transparent.png` for `<link rel="icon">`, `shortcut icon`, and `apple-touch-icon`
- Browser tab will show HerboVilla logo after hard-reload (Ctrl+Shift+R)
- **Optional follow-up:** the full logo gets blurry when browsers downscale to 16×16/32×32. For sharper rendering, upload a square cropped favicon (just the tree mark, no text) in Shopify admin → Online Store → Themes → Customize → Theme settings → Favicon. That overrides the fallback automatically.

### 4. About Us page — major content batch (`sections/about-page.liquid`)

**Hero & showcase stat cards**
- Hero card "250+ Formulations" → **84+ Formulations**
- Showcase tile placeholder "250+ Formulations · 85+ Brands" → **"84+ Formulations · 55+ Products"**
- Figcaption "250+ Formulations" → **84+ Formulations**

**Parent-brand block (body paragraph + card list)**
- Body: "85+ brands, 250+ formulations" → **"55+ products, 84+ formulations"**
- Card list: "85+ Brands across therapy areas" → **"55+ Products across therapy areas"**; "250+ Formulations" → **"84+ Formulations"**
- 35,000+ customers / 22+ states / 1 international market left alone (Krish didn't ask)

**Achievement cards — major rework**
- WHO-GMP: "Awarded 2010 · Renewed continuously" → **"Awarded 2018 · Renewed continuously"**; body rewritten to *"Our product manufacturing under the World Health Organisation's Good Manufacturing Practices — the global gold standard for pharmaceutical production quality."*
- ISO 9001:2015: "Certified 2012" → **"Certified 2023"**
- **AYUSH Ministry Licence card REPLACED** with **Saurashtra Chamber of Commerce & Industry** (title + body rewritten, year line says "Member Certificate")
- State FDA card: title "State FDA Approved **Plant**" → **"State FDA Approved Product"**; removed "Continuously inspected" year line; body kept
- **Removed entire "Schedule T & Schedule M / Compliant since launch" card**
- 35,000+ Customers Served body: "250+ SKU portfolio" → **"84+ SKU portfolio"** (kept "35,000+" since Krish didn't explicitly say to change it — note the trust strip on homepage says "3lakh+" so this is inconsistent; flag if Krish notices)

**Entire "Meet the PRM · HerboVilla Team" section REMOVED** (final step of session)
- Whole `<section class="about-team">` block deleted — section header, 5 team-stat cards, culture block, and Zero/100%/10+yrs/90days list. About Us page now ends after the achievement cards.
- Mid-session Krish had me update individual team stats (QC 10+, R&D 6+, Field Sales Team Members 43+, BAMS 4+, Production Operators 60+, removed 150+ Team Members) and rewrite the culture text. Then he scrapped the whole section. So all that team-stat code is gone — if Krish wants any of it back, restore from git history or rewrite.

### Files pushed this session
```
sections/header.liquid
sections/about-page.liquid   (pushed 3 times across the session)
config/settings_data.json
config/settings_schema.json
layout/theme.liquid
```

### Carry-forward notes for next session
- `sections/social-proof-bar.liquid` still has default `10,000+ Happy Customers` — Krish hasn't pointed at it yet, but flag if he mentions the standalone counter.
- The 35,000+ on the achievement card may be inconsistent with the homepage's "3lakh+" trust line — wait for Krish to call it out before changing.
- Krish still has manual homework: Razorpay KYC, Nimbus Post setup, collection populate (see `Krish's instruction guide.pdf` + section below).
- The `/collections/child-care`, `/collections/skin-care`, `/collections/supplements` collection records still need to be deleted/unpublished in Shopify admin — only the navbar links were removed from theme code.

---

## Session 2026-05-11 — Content/copy corrections pushed to live

Krish gave a batch of content-only corrections to apply across the entire site. All edits made locally + pushed live (push reported success).

### Changes applied
1. **Amazon marketplace URL** → `https://www.amazon.in/l/27943762031?ie=UTF8&marketplaceID=A21TJRUUN4KGV&product=B0CS2Z3JWZ&me=ASQS5905XC63T` (this is Krish's actual Amazon storefront page, not a search). Set in `config/settings_data.json` + `config/settings_schema.json` default. Used everywhere via `settings.marketplace_amazon` — footer chip, contact page chip, about page connect grid.
2. **Meesho marketplace URL** → `https://www.meesho.com/PRMCOMPANY?ms=2` (PRM's actual Meesho store). Same locations.
3. **Business hours** → `Monday - Saturday: 10:00 AM – 6:30 PM` (was a mix of `9:00 AM – 6:00 PM` and `9:30 AM – 6:30 PM`). Updated in: `sections/footer.liquid`, `sections/contact-page.liquid` (display + schema default), `sections/page-template.liquid`, `sections/refund-policy.liquid`.
4. **Trust line** → "Trusted by over **3lakh+** customers across India" (was `10,000+`). Updated in `sections/certifications.liquid` schema default + `templates/index.json` `trust_text` setting. Krish wrote it literally as "3lakh+" so we kept that exact form (not "3 Lakh+" or "3,00,000+") — matches what's stored in the certifications strip on the homepage.
5. **Distribution figures** → site now consistently says **"22+ states & 1 country of active distribution"**. Updated everywhere in `sections/about-page.liquid` + about page templates:
   - Hero stat card: `28+` → `22+` Indian States
   - Showcase stat: `20+` → `22+` States Across India
   - Parent-brand list: `28+ States, 3 Countries` → `22+ States & 1 Country of active distribution`
   - Body paragraphs: `28+ Indian states` → `22+ Indian states`, `3 international markets` / `3 Countries` → `1 international market` / `1 Country`
   - Hero text default (schema + `templates/page.about-us.json` + `templates/page.about.json`): `across 28 states` → `across 22+ states`

### Files pushed
```
config/settings_data.json
config/settings_schema.json
sections/contact-page.liquid
sections/page-template.liquid
sections/footer.liquid
sections/refund-policy.liquid
sections/certifications.liquid
sections/about-page.liquid
templates/index.json
templates/page.about-us.json
templates/page.about.json
```

### Notes for next session
- Krish said "do these rest i tell later on" — more content corrections are queued, scope TBD.
- The `sections/social-proof-bar.liquid` block still has a default of `10,000+ Happy Customers`. We did NOT change it this session because Krish specifically named the "Trusted by over 10,000+..." phrase, not the standalone counter. If he points at it next session, flip to `3lakh+` there too.
- `sections/customer-login.liquid` already says `Trusted by 3,00,000+ Ayurvedic households` — left alone (already aligned with the new figure).

---

## Session 2026-05-02 — Restored hero + shop-by-goal on live (paused, resuming tonight)

Krish reported the homepage hero section was missing and the "Shop by Health Goal" section's sizing/structure looked wrong on live. Diagnosis: local files were intact (untouched since the 2026-04-25 mobile pass) — the live theme had been edited via the Shopify admin theme editor, so live diverged from local.

**Fix applied:** pushed local copies back to live theme `151479124142` to overwrite the editor changes:
- `templates/index.json` — restores hero at top of `order` + 6 shop-by-goal collection blocks (immunity-boosters, hair-skin-care, digestive-health, respiratory-care, joint-pain-relief, womens-health)
- `sections/hero.liquid` — full two-column hero + 6-chip qualifications strip at hero bottom
- `sections/shop-by-goal.liquid` — section structure
- `snippets/collection-card.liquid` — icon-card design (white SVG on `#2D6A4F` green background, icon picked by collection handle)
- `assets/theme.css` — included for safety

Push command used:
```
shopify theme push --theme 151479124142 --allow-live --force \
  --only templates/index.json \
  --only sections/hero.liquid \
  --only sections/shop-by-goal.liquid \
  --only snippets/collection-card.liquid \
  --only assets/theme.css
```

Theme push reported success. Krish has not yet confirmed visual result — verify at `https://prm-herbovilla.myshopify.com` (hard reload) when resuming.

**Krish's next-session intent:** "we will work later on night" — minor changes pending, scope TBD when he returns.

### Lesson learned (carry forward)
If Krish reports something "missing" or "changed" on the homepage, first check whether local files were modified (look at file mtimes vs the last session date in this file). If local is untouched, the divergence is almost certainly the Shopify admin theme editor — re-pushing local overwrites it.

---

## Session 2026-04-25 — Mobile optimization pass

Krish reported the mobile view was unstructured: product page title cut off, hero cramped, trust badges stacked, qualification chips cluttering the hero. Desktop was fine and must stay untouched. All changes are gated behind mobile/tablet media queries.

### Product page (`sections/product-template.liquid`)
- `product-grid` now uses `minmax(0, 1fr)` so child columns cannot overflow their track
- `.product-info` given `min-width: 0` + `max-width: 100%`
- `.product-title` gets `word-wrap / overflow-wrap: break-word / hyphens: auto` so long product titles wrap instead of cutting off
- Description blocks (`.product-description-short`, `.desc-benefits li`, `.product-highlights li`, etc.) get `overflow-wrap: anywhere`
- Added ≤768px breakpoint: title 1.55rem, price 1.45rem, main image padding reduced, thumbnails 64×64
- Added ≤576px breakpoint: title 1.35rem, tightened buttons/quantity selector, breadcrumbs truncate
- **Trust badges now horizontal 3-up on mobile** (`grid-template-columns: repeat(3, 1fr)` at ≤576px) — previously stacked 1fr
- ≤380px breakpoint for tiny phones — further font reductions

### Home hero (`sections/hero.liquid`)
- ≤992px: `.hero__features` **hidden entirely** (the "100% Natural · GMP Certified · Free Shipping Above ₹400" checklist) — Krish wanted it gone on mobile/tablet/iPad
- ≤992px: `.hero__quali-strip` **hidden entirely** (the 6 WHO-GMP / ISO / FSSAI / AYUSH / FDA / Global GMP chips) — home page already has a dedicated Certifications section below the hero
- ≤992px: hero padding tightened to 40px 0 32px, grid to 1 column, feature cards 2-up
- ≤640px: label/title/description/buttons sized down, buttons stack full-width, feature cards 1-up
- ≤380px breakpoint for tiny phones
- Floating badges already hidden on mobile (pre-existing)

### Herbs & Uses (`sections/herbs-uses.liquid`)
- Each category card now **shows only the first half** of the herb list on ≤1024px (mobile/tablet/iPad)
- Liquid loop builds a cleaned herbs array, calculates `half_herbs = ceil(total / 2)`, adds `.herb-card__list-extra` class to items past that index
- CSS hides `.herb-card__list-extra { display: none; }` at `@media (max-width: 1024px)`
- Desktop (>1024px) still shows the full list unchanged

### Featured products grid (`sections/featured-collection.liquid`)
- All `repeat(N, 1fr)` → `repeat(N, minmax(0, 1fr))` so cards can't overflow
- ≤768px: gap 14px, font sizes tightened (vendor 10px, title 13px, price 15px), card radius 12px
- ≤480px: gap 10px, even smaller fonts, compact badges

### Global safeguards (`assets/theme.css`)
- Added "MOBILE OPTIMIZATION — GLOBAL SAFEGUARDS" block at the end of the file
- `html, body { max-width: 100%; overflow-x: hidden }`
- All headings/paragraphs get `overflow-wrap: break-word`
- At ≤768px: all top-level sections clipped to viewport, all grid cells/children get `min-width: 0`
- Featured products forced to 2-up on phones (never 1-up), with tightened card typography
- ≤640px: why-us grid 2-up compact, certifications grid 2-up compact
- ≤420px: tightened products grid, why-us, certifications, section headers, announcement bar

### Files touched this session
- `sections/product-template.liquid`
- `sections/hero.liquid`
- `sections/herbs-uses.liquid`
- `sections/featured-collection.liquid`
- `assets/theme.css`
- `SESSION-CONTEXT.md` (this file)

---

## Still pending from earlier sessions (Krish's homework)

External/manual steps — see `Krish's instruction guide.pdf` for full instructions:

1. **Razorpay** — sign up, complete KYC (1–3 business days), activate in Shopify admin, paste API keys, run a ₹1 test order
2. **Nimbus Post** — sign up, complete KYC (same-day), top up wallet, install Nimbus Shopify channel, configure pickup address
3. **Collections** — generate Shopify Admin API token (custom app), run `python populate-collections.py` from the project folder

---

## Session 2026-04-24 (previous)

### About Us page hero (`sections/about-page.liquid`)
- Hero `min-height: 100vh` so it fills viewport on first paint
- Two-column grid `minmax(0, 1fr) minmax(0, 1fr)` with `width: 100%` on right column
- Logo on white rounded card (radius 22px, padding 36px 40px, soft shadow)
- 4 stat cards (Years of Excellence / Healthcare Pros / Indian States / Formulations)
- CTAs: "Shop Our Products" + "Talk to Us" with SVG icons
- Decorative radial gradients (`.about-hero__decor`)

### About Us page sections
- **"At a Glance" header** — pastel mint card (`#F0FAF4 → #E6F4EA` gradient, `#D4ECDD` border)
- **Showcase tiles** — 165px row height, gap 10px, all 6 tiles dark pastel green palette
- **Achievement cards** — all 8 cards now use WHO-GMP green gradient

### Header (`sections/header.liquid` + `layout/theme.liquid`)
- Replaced "PRM HerboVilla" text with `herbovilla-transparent.png`
- Logo wrapped in white rounded box
- Box dimensions: padding 6px 28px, radius 12px, image height 48px desktop / 40px mobile menu / 42px tablet / 36px small mobile
- `--header-height` = 72px

### PDF guide
- `Krish's instruction guide.pdf` in project root
- Step-by-step beginner instructions for Razorpay, Nimbus Post, Collections population
- Generator script `generate_guide.py` kept for regen

---

## Open design choices we may revisit

- About Us hero `min-height: 100vh` may feel too tall on very short laptop screens — could switch to `min-height: max(640px, 90vh)` if Krish reports this
- Achievement cards are uniformly green (per Krish's request) — previous varied palette in git history if he changes his mind
- Showcase tile placeholders only show when `section.settings.showcase_image_*` is blank

---

## How to resume next session

1. Open this folder in Claude Code: `C:\Users\sonik\Desktop\last prm update\HerboVilla Shopify\prm-herbovilla-theme`
2. Read this file for full context
3. If Krish has more mobile tweaks, the pattern is: edit the relevant `sections/*.liquid` or `assets/theme.css`, then push with `shopify theme push --theme 151479124142 --allow-live --force --only <path>`
4. Desktop (>992px) must stay untouched — gate every change behind `@media (max-width: 992px)` or smaller
