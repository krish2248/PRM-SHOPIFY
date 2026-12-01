# PRM HerboVilla — Shopify admin session handoff (1 Dec 2026)

Context for Claude Code. This was done by Claude (browser) in Krish's Shopify admin
(`admin.shopify.com/store/prm-herbovilla`), working from `ADMIN-TASKS-FOR-BROWSER-CLAUDE.md`.
Store: PRM HerboVilla, https://prmherbovilla.com, INR, prices tax-inclusive, never above MRP.

To-do sheet (live, Krish ticks it): https://claude.ai/artifact/1nNGnHwirTRqsdVHoZMEfP

---

## 1. Summary

| Task | Status |
|---|---|
| 1 Shipping ₹75 below ₹400 / free from ₹400 | ✅ Done + tested at checkout |
| 2 Dermo Neem Soap ₹144 → ₹120 | ✅ Done + verified live |
| 3 FAQ page /pages/faq | ✅ Page done. ❌ Footer link NOT added (theme code — see §4) |
| 4 Currency "Rs." → "₹" | ✅ Done + verified |
| 5 Combo photos + descriptions | ✅ Done (alt text skipped on Krish's decision) |
| 6 Nasal Inhaler | ⚠️ Title fixed. Photos need Krish (file picker) |
| 7 ArthoVilla Roll-On draft | ⚠️ Draft created. Photos need Krish; price to confirm |
| 8 Dev Dashboard app | ⏭️ Skipped (Krish's instruction) |
| ArthoVilla "new design" swap | ❌ Blocked — new design files not in Shopify |
| Contact pages review | ✅ Reviewed, recommendation below (nothing deleted) |

---

## 2. Changes made (old → new)

### Task 1 — Shipping (Settings → Shipping and delivery → General profile)
- **Before:** Domestic zone (India) had one rate: name `Standard`, Flat ₹0.00 (Free), no conditions.
  International zone (UAE, Austria, Australia + 25 more): `Standard` ₹1800.00 — **not touched**. That zone is not in a Market, so it isn't actually selling.
- No courier/app-calculated rates (no NimbusPost/Shiprocket rate) existed.
- **Deviation from instructions:** Shopify's new "Edit shipping option" screen has no "Add conditions / based on order price".
  Instead, each rate has a price plus an **"Offer free shipping → Minimum order amount"** box. Krish approved using one rate.
- **After:** India rate renamed **`Standard Shipping`**, Flat **₹75.00**, ✅ Offer free shipping, minimum **₹400.00**.
  Admin shows: "Standard Shipping — Free for orders ₹400.00 and up — ₹75.00".
- At checkout the ≥₹400 case shows **"Standard Shipping · FREE"** (not a separate "Free Shipping" rate).
- **Tested:** ₹280 cart (Lee Liver Care Syrup) to 364001 Bhavnagar → Shipping **₹75**, total ₹355.
  ₹560.80 cart (+ Glucovilla tablets) → Shipping **FREE**. No order placed. Test cart cleared.
  Note: there will be an **abandoned checkout** with `test@example.com`, name "Shipping Test", phone 9999999999 — that's the test. Ignore/delete it.
- Banner on that page: "Shipping is moving to Markets on July 1, 2027" + "1 app is incompatible with Markets. 1 app may need updated data access." Not acted on.

### Task 2 — Dermo Neem Soap (product ID 9096913780910)
- Title: "PRM Dermo Neem Soap 75g | Neem, Turmeric & Olive Oil | Anti-Acne Ayurvedic Bath Soap for Clear, Smooth & Healthy Skin ( pack of 2)"
- Price **₹144.00 → ₹120.00**. Compare-at price was empty (nothing to clear). Charge tax = Yes (unchanged).
- Verified via `/products/<handle>.js`: price 120, compare_at null.

### Task 3 — FAQ page
- **Before:** `/pages/faq` returned 404. No FAQ page existed.
- **Created:** page "FAQ", content empty, template **`faq`**, Visible, handle `faq`.
  Meta description: "Answers to common questions about PRM HerboVilla Ayurvedic products, orders, shipping, payments and returns."
  Admin page ID: **165957468334**.
- Verified live: title "FAQ – PRM HerboVilla", heading "Frequently Asked Questions", 4 categories
  (Products & Ingredients, Orders & Shipping, Returns & Refunds, Payment & Security), "Contact Us" → /pages/contact.
- **Footer link: NOT added.** See §4.1.

### Task 4 — Currency formatting (Settings → General → Store defaults → Currency display → Change currency formatting)
| Field | Old | New |
|---|---|---|
| HTML with currency | `Rs. {{amount}}` | `₹{{amount}} INR` |
| HTML without currency | `Rs. {{amount}}` | `₹{{amount}}` |
| Email with currency | `Rs. {{amount}}` | `₹{{amount}} INR` |
| Email without currency | `Rs. {{amount}}` | `₹{{amount}}` |
- Verified: product page and cart show "₹", no "Rs.", no "₹₹".

### Task 5 — Combos
**5a. Rome Oil & Capsules COMBO** (ID 9125503860910, handle `rome-oil-capsules`, ₹374)
- Before: description empty, 0 media, Type None.
- After: description added (HTML, as given in the task file), Type `Ayurvedic Product`.
- Media (via **Select existing**, since the files were already in Files): RomeOil1.jpg, RomeCapsules1.jpg, RomeOil2.jpg, RomeCapsules2.jpg — in that order.
  ⚠️ These are the **same files** used by the single Rome Oil / Rome Capsules listings (file shows "Used in Products (2)").

**5b. ArthoVilla Oil & Syrup COMBO** (ID 9125503271086, handle `arthovilla-oil-syrup-combo`, ₹239)
- Before: description empty, 0 media, Type None.
- After: description added, Type `Ayurvedic Product`.
- Media added via **Add media from URL** (exact URLs from the task file). Shopify created **new copies** of the files:
  `Arthovillaoilpage1_..._cf6d8ff7...jpg`, `arthovillasyrup1_6f87c07e...jpg`, `Arthovillaoilpage2_..._cdc0e404...jpg`, `arthovillasyrup2_63eb1823...jpg`
  (product CDN names: `Arthovillaoilpage1_36e147c2…`, `arthovillasyrup1_173ef852…`, `Arthovillaoilpage2_4d2e8fe3…`, `arthovillasyrup2_a1441b81…`).
  Order: oil1, syrup1, oil2, syrup2. Reason for URL method: Files had many near-identical ArthoVilla names, so picking by name wasn't safe.

**Alt text: skipped on both** (Krish chose "skip"). Reason: alt text is stored per file in Shopify. Rome combo files are shared with the single Rome listings, so a combo alt would show there too.
Note: the ArthoVilla combo files are separate copies, so combo alt text could be set there safely later.

### Task 6 — Nasal Inhaler (ID 9096910471342)
- Title **"…Instant Sinus, Cold & Headache Relief ( pack of 4))" → "…Instant Sinus, Cold & Headache Relief (Pack of 4)"**. Saved. Handle unchanged.
- Media: still **0 photos**. Needs Krish (browser extension can't open the local file picker).
- Alt text not set yet (do it after upload: "PRM Ayurvedic Nasal Inhaler, pack of 4").

### Task 7 — ArthoVilla Roll-On (new product, ID **15515864662190**) — **Status: Draft**
- Title: `ArthoVilla Pain Relief Roll-On 50ml | Ayurvedic Joint & Muscle Pain Relief, 14 Herbal Oils` (contains "Roll-On" for the brochure logic)
- Description: as in the task file (14 oils list, uses, how to use, external use only).
- Price ₹144.00 (placeholder), Compare-at ₹160.00 (MRP). Charge tax: Yes (same as other products).
- Inventory tracked, quantity 0 at "Plot No.343, 1-A". Weight 0.1 kg. Physical product.
- Type `Ayurvedic Product`, Vendor `PRM HerboVilla`, Collection **Joint & Pain Relief**.
- Category: left uncategorized. Tags: none. Template: Default product.
- Verified NOT in public `/products.json`.
- Media: **none yet** — Krish to upload `Arthovilla roll on2.jpg` (first) and `Arthovilla roll on.jpg`.

---

## 3. Findings (not changed — for Krish / MD sir / Claude Code)

### 3.1 ⚠️ HIGH: Cash on Delivery promised but not enabled
- Settings → Payments shows only **Razorpay** ("Cards, UPI, NB, Wallets by Razorpay") + PayPal (inactive). **No COD / manual payment method.**
- Checkout payment step showed only "Razorpay Secure (UPI, Card, Int'l Card, Apple Pay)".
- But COD is promised in: **FAQ** (Payment methods list), **Shipping Policy** ("Cash on Delivery available on eligible pincodes…", section 05), **Returns policy** (COD refund row, "repeatedly refusing COD…").
- Decision needed: enable COD (Settings → Payments → Manual payment method → Cash on Delivery, or via Razorpay/NimbusPost) **or** remove COD text from the FAQ template + both policy pages.

### 3.2 FAQ template content issues (theme `faq` template — Claude Code)
- "We offer FREE shipping on all orders **above ₹400**" → should be "**₹400 and above**" (matches cart/policy/checkout).
- Refund timing mismatch: FAQ says "processed within **7–10 business days after we receive** the returned product"; Returns policy says refund **initiated within 2 business days of approval** (then 2–10 days by method). Align.
- "100% natural… never add artificial colors, flavors, or **preservatives**" — syrups usually contain a preservative (e.g. sodium benzoate). Check labels; soften if needed (claims risk).
- "Currently we only ship within India" — true in practice, but Shipping has an unused International zone (28 countries, ₹1800) that isn't in a Market. Leave or remove; just be aware.
- Consistent and fine: 48-hour damaged report, 7-day unopened returns, 5–7 / metro 3–5 business-day delivery.

### 3.3 Footer has no "FAQs" link
- Footer legal links (Terms & Conditions, Returns Refund & Exchange, Shipping Policy, Privacy Policy) are **hard-coded** in the theme footer section: `section#shopify-section-footer > footer.footer > .container > .footer-bottom > .footer-legal`.
- Navigation → "Footer menu" contains only "Search" and isn't used by this footer. Main menu: Home, All Product, Ayurveda, New Arrivals, Cart, Profile, Contact, Best Seller.
- The homepage HTML has **0** references to `/pages/faq`. The task file said the footer and My Account page link to /pages/faq — not true on the live theme. Maybe it's in an unpublished theme version?

### 3.4 Contact pages
| Page | Handle | Admin ID | Template | Content | Linked from site | Verdict |
|---|---|---|---|---|---|---|
| Contact | `/pages/contact` | 111681929390 (Dec 10, 2025) | `contact` | Full: address, phone +91-9227928075, contact@prmpharmaceuticals.com, hours Mon–Sat 9–6, marketplaces, form (name, email, phone, subject dropdown, message) | ✅ yes | **KEEP** |
| Contact | `/pages/contact-1` | 114383323310 (Mar 14, 2026) | Default page | Empty | ❌ no | **Delete** (Krish to do; not deleted per rules) |
- On /pages/contact, "Brand Websites" shows **"HerboVilla Store prm-herbovilla.myshopify.com"** → should be prmherbovilla.com. "Also Shop Us On" lists Amazon (footer doesn't) — verify the link.

### 3.5 Prices to check vs MRP
- **Kesar Baby Soap ₹144** and **Aloy Care Herbal Soap ₹144** — same pattern as Dermo Neem (pack of 2 at ₹144). If MRP is ₹60/soap, they're above MRP.
- Dermo Neem's theme pack picker shows **"Single ₹120 / Pack of 3 ₹360 / Pack of 5 ₹600"** on a pack-of-2 listing. "Single" is misleading → relabel (theme).

### 3.6 ArthoVilla listings & files (for the new-design swap)
Live ArthoVilla products (storefront):
| ID | Handle (start) | Price | Current images |
|---|---|---|---|
| 9125503271086 | arthovilla-oil-syrup-combo | ₹239 | 4 (new copies, see 5b) |
| 9036373622958 | prm-artho-villa-ayurvedic-arthritis-tablet-30-tabs-pack-of-2 | ₹280.80 | arthovillatablets1–5.jpg |
| 9036373557422 | prm-artho-villa-ayurvedic-arthritis-syrup-200ml-pack-of-2-re… | ₹280 | arthovillasyrup1–5.jpg |
| 9036373393582 | prm-artho-villa-ayurvedic-pain-reliever-oil-60ml-pack-of-2-f… | ₹336 | Arthovillaoilpage1–6_*.jpg |
| 8940287459502 | artho-villa-ayurvedic-arthritis-syrup-200ml-pack-of-2-reliev… (older duplicate) | ₹280 | ArthovillaSyrup3d.png |
| 8940281299118 | arthovilla-ayurvedic-pain-reliever-oil-60ml-pack-of-2-for-jo… (older duplicate) | ₹224 | Arthovillaherbaloil60ml3dNew.png |
- Note: two "60ml pack of 2" oil listings at **different prices (₹224 vs ₹336)**. Duplicate listings are on Krish's "MD sir decides" list.
- In Content → Files: `Arthovilla_oil_page_1–6.jpg` and `arthovilla_syrup_1–5.jpg` (13 Mar) are **byte-identical duplicates** of the live files (same sizes), 0 references.
  The "_New" PNGs (`Arthovilla_herbal_oil_60ml_3d_New.png`, `arthovilla_oil_100ml_3d_New.png`, etc.) date from **6 Mar 2026** (older). Also present: `arthovilla_tablet_single.png`, `Arthovilla_Tablet_Strip.png`, `arthovilla_oil_banner_2.png`, `arthovillaoilsingle.png`, side shots.
- **Conclusion:** the "new design" Krish mentioned is not in Shopify. It needs uploading first.

### 3.7 Other
- Admin shows **"Orders 3"** badge — open orders needing attention.
- Two pages named "Contact" (see 3.4).
- Cart was empty before testing and was emptied after.

---

## 4. For Claude Code specifically (theme / code work)

1. **Add FAQs link to the footer**: in the footer section's `.footer-legal` block, add `<a href="/pages/faq">FAQs</a>` (match existing link markup/classes). Also check the My Account / customer page for a FAQ link to `/pages/faq`.
2. **FAQ template text fixes** (`templates/page.faq.*` / its section):
   - "above ₹400" → "₹400 and above".
   - Refund timing → align with Returns policy (initiated within 2 business days of approval; bank time 2–10 business days by method).
   - COD line in Payment methods → keep or remove depending on §3.1 decision.
   - "100% natural / no preservatives" → soften unless labels confirm.
3. **COD text in Shipping Policy + Returns pages**: remove if COD won't be enabled (§3.1).
4. **Contact page section**: replace `prm-herbovilla.myshopify.com` with `prmherbovilla.com`. Verify the Amazon link.
5. **Dermo Neem pack picker label**: "Single" → e.g. "1 pack (2 soaps)" on pack-of-2 listings (check the pack-size logic generally).
6. **Grievance Officer name** in theme (already on Krish's list for Claude Code).
7. **Bulk price work** later needs the Admin API app (Task 8, skipped today — Krish will create it in the Dev Dashboard with read_products/write_products and hand over the secret himself).

---

## 5. For Krish (admin, needs a human)

| # | Task | Where |
|---|---|---|
| 1 | Check 3 open orders | Orders |
| 2 | Decide COD: enable or remove promise | Settings → Payments |
| 3 | Nasal Inhaler photos: `PRM Inhaler (2).jpg` first, `PRM Inhaler.jpg`; alt "PRM Ayurvedic Nasal Inhaler, pack of 4" | Products → 9096910471342 |
| 4 | ArthoVilla new design: upload to Content → Files, then tell Claude the filenames to swap on all listings | Content → Files |
| 5 | Roll-On photos: `Arthovilla roll on2.jpg` first, `Arthovilla roll on.jpg` | Products → Drafts → 15515864662190 |
| 6 | Roll-On final price + stock → set Active | same |
| 7 | Delete empty `/pages/contact-1` (ID 114383323310) | Online Store → Pages |
| 8 | Check Kesar Baby Soap / Aloy Care Soap ₹144 vs MRP | Products |
| 9 | Clean up unused duplicate ArthoVilla files (0 references only) | Content → Files |
| 10 | Check which app is incompatible with Markets before 1 Jul 2027 | Settings → Shipping |
| 11 | Alt text: product-specific alt on single Rome listings; combo alt on ArthoVilla combo copies | Products |

**MD sir decides (unchanged today):** Saheli Anti-Acne Soap sold-out · prices ending in 80/50 paise · Platigem pack/price · Cofula sheet price · August MRP rollout · ArthoVilla duplicate syrup/oil listings · Nasofresh · pack discounts · review app · product title clean-up.

---

## 6. Deliberately NOT done
- Theme code: not edited at all (task-file rule).
- Nothing deleted (pages, files, rates, products).
- No orders placed. No payment/tax/app settings changed.
- International shipping zone untouched.
- Task 8 skipped.
- Alt text on combo photos skipped (Krish's choice).
