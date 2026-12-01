# Shopify admin tasks for PRM HerboVilla (for Claude in Chrome)

## Context (read first)
- Store: **PRM HerboVilla** (Ayurvedic products by PRM & Company, Bhavnagar, Gujarat). Public site: https://prmherbovilla.com
- Admin: https://admin.shopify.com/store/prm-herbovilla (I, Krish, am already logged in, in this browser).
- Currency INR. All prices on the site are **inclusive of tax**. Never set a selling price above the product's MRP.
- **Rules for you:**
  1. Do ONLY the tasks below. Don't change the theme, apps, payments, taxes, or any product not named here.
  2. Before each change, read the current value and tell me "was X → now Y". Stop and ask me if the screen doesn't
     match what's described here (for example, a shipping rate set up by a courier app).
  3. Click **Save** after each change, then check it on the public site where a check step is given.
  4. Never delete a product, rate or page. If something looks like it should be deleted, ask me.
  5. At the end, give me a table: task → done / skipped / needs me, plus anything odd you noticed.

---

## Task 1 — ₹75 shipping below ₹400, free from ₹400 (URGENT: checkout charges ₹0 today)
**Why:** the website (cart, Shipping Policy, FAQ) promises "₹75 shipping on orders below ₹400, free at ₹400+",
but checkout currently charges ₹0 on every order (tested on a ₹257 cart to Mumbai and Bhavnagar).

**Where:** Admin → **Settings** (bottom left) → **Shipping and delivery** → under "Shipping", open the
**General shipping rates** profile (may be named "General") → find the zone that contains **India** (domestic).

**Do:**
1. Note the rates already in the India zone (name, price, conditions) and report them to me.
2. If there is a **₹0 / Free** rate with **no conditions**: click **⋯ → Edit rate** → **Add conditions** →
   "Based on order price" → **Minimum price ₹400.00**, leave maximum empty. Name it **"Free Shipping"**. Done.
   If there is no free rate, click **Add rate** and create it the same way (price ₹0, min ₹400).
3. Click **Add rate** → Rate type: **Use flat rate** → Name: **"Standard Shipping"** → Price: **₹75.00** →
   **Add conditions** → "Based on order price" → Minimum **₹0.00**, Maximum **₹399.99**. Done.
4. If any OTHER rate exists in the zone (e.g. "Express", or a carrier/app-calculated rate like NimbusPost or
   Shiprocket), **don't touch it**, just report it.
5. **Save** (top right).

**Check:** open https://prmherbovilla.com, add one ₹280 product to the cart, go to checkout, enter any Indian address
(pin code 364001, Bhavnagar, Gujarat). The shipping line must show **₹75**. Then add a second product (total ≥ ₹400)
and it must show **Free**. **Don't place the order**; close the checkout tab.

---

## Task 2 — Dermo Neem Soap price ₹144 → ₹120 (selling above MRP)
**Why:** the listing is a pack of 2; MRP is ₹60 per soap = ₹120. Selling at ₹144 is above MRP (not allowed in India).
Krish confirmed ₹120.

**Where:** Admin → **Products** → search **"Dermo Neem Soap"** → open
**"PRM Dermo Neem Soap 75g | Neem, Turmeric & Olive Oil | Anti-Acne Ayurvedic Bath Soap … ( pack of 2)"**
(product ID 9096913780910, URL ends in `/products/9096913780910`).
Note: "Dermo Soap" and "Dermo Syrup" are DIFFERENT products: don't edit them.

**Do:** In the **Pricing** card: Price **144.00 → 120.00**. If "Compare-at price" has a value **≤ 120**, clear it; if it's
above 120, leave it and tell me. Don't change anything else. **Save**.

**Check:** https://prmherbovilla.com/products/prm-dermo-neem-soap-75g-neem-turmeric-olive-oil-anti-acne-ayurvedic-bath-soap-for-clear-smooth-healthy-skin-pack-of-2
shows ₹120.

---

## Task 3 — Create the FAQ page (currently "Page not found")
**Why:** the footer "FAQs" link and the My Account page link go to /pages/faq, which is a 404. The theme already has a
ready-made FAQ design with all the questions inside it; it only needs an empty page that uses that template.

**Where:** Admin → **Online Store** → **Pages** → **Add page**.

**Do:**
1. Title: **FAQ**
2. Content: leave **empty** (the template fills it).
3. Right side, **Theme template**: choose **faq** (shows as "faq" in the dropdown).
4. Visibility: **Visible**.
5. Scroll to **Search engine listing** → Edit → URL handle must be exactly **faq** (so the address is /pages/faq).
   Meta description: `Answers to common questions about PRM HerboVilla Ayurvedic products, orders, shipping, payments and returns.`
6. **Save**.

**Check:** https://prmherbovilla.com/pages/faq shows a "Frequently asked questions" page with question categories (not
"Page Not Found"). Also click "FAQs" in the site footer: it should open the same page.

---

## Task 4 — Currency shows "Rs." instead of "₹" (checkout and emails)
**Where:** Admin → **Settings** → **General** → **Store defaults** → **Currency display** → **Change formatting**
(or "Currency formatting").

**Do:** report the 4 current values to me first, then set:
| Field | New value |
|---|---|
| HTML with currency | `₹{{amount}} INR` |
| HTML without currency | `₹{{amount}}` |
| Email with currency | `₹{{amount}} INR` |
| Email without currency | `₹{{amount}}` |
**Save**.

**Check:** open any product page on https://prmherbovilla.com and the cart: prices should show "₹" (not "Rs." and
not "₹₹"). If you see a double "₹₹" anywhere, tell me where.

---

## Task 5 — Photos for the two combo listings that have none (+ descriptions)
**Why:** "Rome Oil & Capsules COMBO" (₹374) and "ArthoVilla Oil & Syrup COMBO" (₹239) show a blank image and no
description. No combo photo exists yet, so use the photos of the two products inside each combo.

**Where:** Admin → **Products** → search the combo name → open it → **Media** card → **Add media from URL**
(the small link/dropdown next to "Upload new"). Paste one URL at a time.

### 5a. Rome Oil & Capsules COMBO (product ID 9125503860910)
Add these 4 images, in this order:
1. https://cdn.shopify.com/s/files/1/0727/4859/7422/files/RomeOil1.jpg
2. https://cdn.shopify.com/s/files/1/0727/4859/7422/files/RomeCapsules1.jpg
3. https://cdn.shopify.com/s/files/1/0727/4859/7422/files/RomeOil2.jpg
4. https://cdn.shopify.com/s/files/1/0727/4859/7422/files/RomeCapsules2.jpg

Alt text for each: "PRM Rome Oil and Rome Capsules combo".
Description (paste into the Description box):
> **PRM Rome Oil & Rome Capsules Combo**
> A combo of two PRM Ayurvedic wellness products for daily strength, stamina and vitality:
> - **PRM Rome Oil:** an Ayurvedic massage oil made with 11 herbs, including Ashwagandha, Kesar and Shilajit.
> - **PRM Rome Capsules:** an Ayurvedic supplement made with 17 herbs, including Shilajit, Safed Musli and Ashwagandha.
>
> Use as directed on each pack. Read the label before use. Not for children.

Also set **Product type** = `Ayurvedic Product` (same as the other listings). **Save**.

### 5b. ArthoVilla Oil & Syrup COMBO (product ID 9125503271086)
Add these 4 images, in this order:
1. https://cdn.shopify.com/s/files/1/0727/4859/7422/files/Arthovillaoilpage1_20d463b0-d87c-44b0-9010-82e5a47ae937.jpg
2. https://cdn.shopify.com/s/files/1/0727/4859/7422/files/arthovillasyrup1.jpg
3. https://cdn.shopify.com/s/files/1/0727/4859/7422/files/Arthovillaoilpage2_0eb27be3-70c5-4158-990f-8240f137cd75.jpg
4. https://cdn.shopify.com/s/files/1/0727/4859/7422/files/arthovillasyrup2.jpg

Alt text: "ArthoVilla Oil and ArthoVilla Syrup combo".
Description:
> **ArthoVilla Oil & Syrup Combo: Ayurvedic Joint Care, Inside and Out**
> - **ArthoVilla Oil:** an Ayurvedic massage oil made with 14 traditional oils, such as Mahanarayan, Mahamash,
>   Gandhpura and Nirgudi. Massage gently over the joints and muscles.
> - **ArthoVilla Syrup:** a multi-herbal Ayurvedic syrup made with 15 herbs, such as Sunthi, Hadsakal, Daruharidra and
>   Ashwagandha, to support joint comfort and mobility.
>
> Use as directed on each pack. Read the label before use.

Product type = `Ayurvedic Product`. **Save**.

**Check:** both combo pages on prmherbovilla.com show the photos (search the site for "combo").

---

## Task 6 — Nasal Inhaler photos (listing has 0 photos) — NEEDS KRISH FOR THE FILE PICKER
**Product:** Admin → Products → search **"Nasal Inhaler"** →
"PRM Ayurvedic Nasal Inhaler for Blocked Nose Relief | Menthol, Camphor & Eucalyptus | … ( pack of 4))"
(product ID 9096910471342).

**Do:**
1. Open the product, click **Upload new** in the Media card. **Stop and tell Krish to pick the files** (a browser
   extension can't choose files on the computer). Files, in this order:
   - `C:\Users\sonik\Desktop\Everything\last prm update\HerboVilla Shopify\All product 3d photo\PRM Inhaler (2).jpg` (product shot, must be first)
   - `C:\Users\sonik\Desktop\Everything\last prm update\HerboVilla Shopify\All product 3d photo\PRM Inhaler.jpg` (info slide)
2. Once uploaded, set alt text "PRM Ayurvedic Nasal Inhaler, pack of 4" and fix the title's double bracket at the end:
   `( pack of 4))` → `(Pack of 4)`. **Save**.

**Check:** the product page on the site shows the photo.

---

## Task 7 — Create the ArthoVilla Roll-On listing as a DRAFT (not visible to customers)
**Why:** new product, not on the site. The website price hasn't been decided yet, so it stays **Draft** until Krish
confirms the price.

**Where:** Admin → **Products** → **Add product**.

**Do:**
- Title: `ArthoVilla Pain Relief Roll-On 50ml | Ayurvedic Joint & Muscle Pain Relief, 14 Herbal Oils`
  (keep the words "Roll-On" in the title: the website attaches the brochure based on them).
- Description:
  > **ArthoVilla Pain Relief Roll-On (50 ml)**
  > An easy, no-mess roll-on made with 14 herbal oils: Gandhpura, Satphudina crystal, Kapoor crystal, Til, Mahanarayan,
  > Devdaru, Arand, Mahavishgarbh, Mahamash, Malkangni, Nirgudi, Mirch, Taj and Sarsav.
  > Useful for joint and knee pain, muscular strains and body aches.
  > **How to use:** roll gently over the affected area 3–4 times a day. For external use only. Avoid eyes and broken skin.
- Price: **144.00** (temporary placeholder), Compare-at price: **160.00** (MRP).
- Charge tax: same as other products (open any existing product in a second tab and copy its tax setting).
- Inventory: track quantity ON, quantity **0** for now. Weight: **0.1 kg**.
- Product type: `Ayurvedic Product`. Vendor: `PRM HerboVilla`. Collection: **Joint & Pain Relief**.
- Media: **Krish picks the files** (same as Task 6):
  `…\HerboVilla Shopify\All product 3d photo\Arthovilla roll on2.jpg` (product, first) and `Arthovilla roll on.jpg` (info slide).
- **Status: DRAFT** (right side). Don't make it Active.
- **Save**.

---

## Task 8 (only if Krish says go) — Dev Dashboard app for Admin API access
**Why:** lets Claude Code update prices in bulk later. Shopify retired the old "Develop apps" in admin on 1 Jan 2026,
so it's done in the **Dev Dashboard**.
**Steps:** go to https://dev.shopify.com/dashboard (same login) → **Create app** → name `HerboVilla Claude Code` →
in the app's **Configuration / Access scopes**, add **read_products** and **write_products** → release the version →
**Install** it on the store **prm-herbovilla**.
**Don't paste the Client secret into this chat.** Tell Krish where it is (app → Settings → Client credentials), and
he'll hand it to Claude Code himself.

---

## NOT for you (Krish decides these with MD sir; don't change)
Saheli Anti-Acne Soap sold-out status · prices ending in 80/50 paise · Platigem Tablets pack/price · Cofula sheet price ·
the August MRP rollout · ArthoVilla duplicate syrup/oil listings · Nasofresh · pack discounts · review app ·
product title clean-up · Grievance Officer name (goes in the theme, done by Claude Code).
