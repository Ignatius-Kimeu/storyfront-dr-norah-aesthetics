# Dr Norah Aesthetics & Wellness Hub — project context

A stranger's briefing. Everything needed to pick this build up cold.

---

## The business

| | |
|---|---|
| **Trading name** | Dr. Norah Aesthetics & Wellness Hub |
| **Owner / practitioner** | Dr. Norah Machio |
| **Niche** | Aesthetics & skin clinic, doctor-led (aesthetics + regenerative medicine) |
| **Address** | Devan Plaza, 4th Floor, Crossway Road, Westlands, Nairobi (Plus code PRM4+M3) |
| **Geo** | -1.2658031, 36.8051382 |
| **Phone / WhatsApp** | **0108 481 936 / +254 108 481 936**, confirmed by Ignatius on 26 Sep 2026 for both calls and WhatsApp |
| **Conflicting number** | 0757 022 029 appears on her Linktree phone icon and in one IG caption. **Not used.** Raise it on the call. |
| **Email** | aestheticsandwellnesshub@outlook.com |
| **Hours (Google)** | Mon–Fri 8am–5pm · Sat 9am–1pm · Sun closed |
| **Google rating** | **5.0 from 13 reviews** (checked 26 Sep 2026; all 13 are 5★) |
| **Facebook** | "Dr. Norah Aesthetics and Wellness Hub": 57 followers, 0 reviews. **Page URL not captured**, so it's not linked. |
| **Clinic Instagram** | @aestheticsandwellnesshub: 110 posts, 95 followers |
| **Personal / creator handle** | @uncomplicateskincare. TikTok "Dr. Norah Machio \| Skin MD": 3,070 followers, 23.6K likes. IG: ~1.8–1.9k followers. YouTube: ~60 subscribers. |
| **Linktree** | linktr.ee/aestheticsandwellnesshub (one link: Calendly) |
| **Calendly** | calendly.com/aestheticsandwellnesshub/consultwithdrnorah: "Virtual Skin Consultation (KES 1,500 Per Session)", 1 hr. On 26 Sep 2026: no September slots, Saturdays only in October, 9:00–11:00 start times. |

### Branch and tier

**Branch A: no website.** Re-confirmed 26 Sep 2026. Her Google listing's website field shows `wa.me` and `linktr.ee` only. No domain was found under the clinic name or her name.

**Tier built: Standard (KES 65,000).** Not Standard + WhatsApp Booking. The reasoning:
- Calendly covers **virtual** consultations only.
- In-clinic has no booking flow, but her own rule is "every treatment begins with a consultation", so the site only has to route people into one of two consults.
- Every booking CTA is therefore a **two-door pair**: **Virtual → Calendly** (primary on dark) and **In-clinic → WhatsApp** (pre-filled request with name / preferred day / concern placeholders).
- The WhatsApp booking form stays the upsell if she says in-clinic enquiries arrive messy.

Six pages plus a 404, the top of the Standard band. That size is justified by 13 real reviews, 12 real films and 9 real treatments.

The Batch 8 lead list originally recommended Starter; Ignatius chose Standard.

### Domain situation

No domain is owned, none has lapsed, and there's nothing to recover. Candidates are `drnorah.co.ke` and `drnorahaesthetics.co.ke`. **Neither has been checked for availability.**

---

## Brand identity

Colours were extracted at pixel level from her own `dr norah logo.jpg`. **Chosen: Palette P1 "Logo true", Type F3, Hero H2 "The Serum Drop", Thumbnails T4 "Photo + icon chip".**

| Token | Hex | Source / use |
|---|---|---|
| `--forest` | `#013B1F` | Logo background (range #003118 → #004828) |
| `--deep` | `#012219` | Deep green from her posters: dark bands, hero |
| `--deeper` | `#00160F` | Footer |
| `--gold` | `#DCC654` | Lotus + rule line. **Dark backgrounds only.** |
| `--gold-ink` | `#6F5F14` | Gold for text on light (6.22:1 on ivory) |
| `--ivory` | `#FBFEFC` | Wordmark white: page background |
| `--mist` | `#EEF3EF` | Alternating light band |
| `--muted` | `#3F544A` | Secondary text (8.02:1) |
| `--on-dark` | `#D9E4DD` | Body text on dark (12.9:1) |

**Fonts (F3):**
- Cormorant Garamond: display.
- Barlow Condensed: labels and treatment names, matching the condensed headlines on her posters.
- Jost: body text.

**Logo files:** `images/logo-light.png` (for dark backgrounds) and `images/logo-dark.png` (for light backgrounds). Both were keyed to transparency from her logo, recoloured per background, and cropped. The favicon is her gold lotus on forest (`favicon.png`, `favicon-512.png`, `apple-touch-icon.png`).

**Note:** there are two lotus variants in her material. The attached logo has a clean outline; the Calendly carousel has an ornate one with a heart. The site uses the clean one from the logo file.

**Motif:** the lotus. It's drawn as SVG line art on page heroes and CTA bands, and rendered in 3D as the ripple bloom in the hero.

---

## Pages built

| File | Content |
|---|---|
| `index.html` | 3D hero (H2) · reputation strip · four concerns · two-door consult · 3 treatments · the approach (founder quote + 4 steps) · 4 films · 3 reviews · CTA. Carries the JSON-LD. |
| `treatments.html` | 9 offerings in 4 groups (Consultation / Skin / Hair / Medical-grade skincare) with filter chips. Each card has a WhatsApp "Ask" link pre-filled with the treatment name. |
| `about.html` | **Founder first:** founder's-story film plus the story extracted from its captions, then how she works. **Studio second:** Devan Plaza, with 3 real stills from her clinic video. Then 3 reviews. |
| `films.html` | Two-column grid of 12 films: 2 "Inside the clinic" + 10 TikToks sorted by views. |
| `reviews.html` | All 13 Google reviews, verbatim, in a masonry layout. Leave-a-review button. |
| `contact.html` | Two doors · address/hours/contact · keyless Google Maps embed · privacy line. |
| `404.html` | On-brand. |

The footer has no page-to-page links, per spec. All internal links are relative.

---

## Hero (H2 · "The Serum Drop") — technical

- **File:** `assets/hero3d.js`, an ES module.
- **three.js 0.160.0** loads from cdn.jsdelivr.net via an import map in `index.html`, along with `RoomEnvironment` for reflections.
- **The bottle:**
  - Lathe-geometry glass body with physical transmission.
  - Opaque gold serum inside. It must stay opaque: transmissive-inside-transmissive doesn't render in three.js.
  - Metal gold collar, rubber bulb, glass pipette.
  - Cream label bearing her lotus. No product name, so we don't imply a product line.
- **The loop:** a gold drop forms, stretches and falls, then three ripple rings expand and **her lotus outline blooms on the surface**. It repeats every 4.4 seconds.
- **Interaction:** follows the cursor on desktop, device tilt on mobile. Fades out on scroll and pauses when off-screen.
- **Mobile layout:** bottle top-centre, copy below. The dark surface disc is hidden on phones because it cut across the headline.
- **Fallbacks:**
  - A static SVG bottle shows when WebGL isn't available or with `prefers-reduced-motion`.
  - A **6-second watchdog in `site.js`** shows the fallback if the CDN fails. It was triggered for real during QA by a DNS outage.
  - If WebGL arrives late, it reclaims the hero.

## Films (T4) — behaviour

- **Thumbnails:** a real frame from each video, plus a views badge, a small play button top-right, and a translucent chip with a gold icon tile and a few words. All of it is HTML over a poster JPG, not baked into the image.
- **Icons:** 14 inline SVGs, one per topic, drawn in the same line style as her poster medallions.
- **No autoplay.** Videos use `preload="none"` and a `data-src` attribute; nothing downloads until a thumbnail is tapped.
- **One at a time:** tapping a film pauses any other. Sound is on, since the user tapped.
- **Controls while playing:** pause and fullscreen buttons, plus a thin gold progress bar. Tapping the video also pauses it.
- **On pause or end, the thumbnail comes back.** Films auto-pause when scrolled out of view.
- **View badges** round down with a plus sign:

| Clip | Actual views | Badge |
|---|---|---|
| Dettol & Vaseline | 440.7k | 440k+ |
| Use this, not that | 157.9k | 157k+ |
| Pairing niacinamide | 120k | 120k+ |
| Overrated skincare | 97k | 97k+ |
| Cleanser by skin type | 40.3k | 40k+ |
| Actives that don't mix | 24.7k | 24k+ |
| Eating your skincare | 22.2k | 22k+ |
| Dove bar soap | 22.2k | 22k+ |
| Quitting soap | 11.6k | 11k+ |
| Supplements for glow | 10.5k | 10k+ |

  The combined total is 947.1k, shown site-wide as **940k+**.
- **Other badges:** the 2 clinic clips have no view counts and are badged "In clinic". The founder film is badged "Founder's story".
- **Encoding:** H.264, 540px wide, CRF 27, faststart. The founder film and the lesion clip are 480px at CRF 30. Total video payload is ~25 MB, but none of it loads until played.
- **Verified by `build/player_test.py`:** no autoplay; no video source requested before a click; playing film 4 stops film 3; pause brings back the thumbnail.

---

## Content provenance — what came from where

**Everything published is traceable. Nothing was invented.**

| Content | Source |
|---|---|
| Treatments + bullet points | Her own IG treatment posters: Professional Skin Consultation, Glow Hydrafacial, Microneedling with PRP (Face), Skin Lesion Removal, Hair Microneedling with PRP, Advanced Hair Restoration Therapy, Chemical Peel. Wording is lightly paraphrased. |
| Barrier repair + medical-grade skincare | Her Google Business "From the owner" post, 9 Apr 2026 |
| Concerns (acne / pigmentation / premature ageing / hair loss) | Her IG, FB and TikTok bios |
| Virtual consult price KES 1,500, 1 hr | Her Calendly |
| "Every treatment begins with a consultation." | Her own IG carousel |
| Founder story + quotes | Burned-in captions of `founder's story.mp4`, read frame by frame |
| "Medical doctor", "5+ years clinical experience" | NurseNuggets speaker graphic (client upload); TikTok bio "Doctor", "Skin MD" |
| University of Nairobi | Her LinkedIn, per Google search snippet |
| 13 reviews | Google, all 13 via client screenshots on 26 Sep 2026. Verbatim, typos kept; surnames shortened to an initial. |
| Rating, hours, address | Google listing, 26 Sep 2026 |
| Clinic stills (sign, treatment room, instrument tray) | Frames from her own clinic BTS video |
| Films | Client uploads from her TikTok and Instagram |
| "Procedures begin with a consultation form and written consent" | Seen on screen in her hairline BTS video (the consent form) |

### Deliberately NOT used

- **The treatment poster imagery.** Every model on her IG posters is **AI-generated**, not her clinic or patients. The site uses 3D, icons and real video frames instead (client decision 3a).
- **A stock photo:** slide 5 of her "Book your virtual consult" carousel.
- **The clinic's M-Pesa paybill number** (visible in the founder video b-roll). It isn't transcribed anywhere on the site.
- **Unconfirmed prices.** Every treatment says "Priced at consultation" (decision 5a).
- **"Dermatologist".** Two reviewers call her one, and they're quoted verbatim. The site itself never says it (decision 8a).

### Flagged — confirm on the call

1. **Phone conflict.** Her Linktree phone icon and one IG post use **0757 022 029**; everything else uses 0108 481 936. Ask which is current and get the Linktree fixed.
2. **KMPDC registration.** Not verified. When she supplies it, it can go on the About page.
3. **Google review link.** It currently uses her CID link (`maps?cid=868537781408700345`), which opens her listing; the visitor then taps "Write a review". Swap in `search.google.com/local/writereview?placeid=ChIJ…` once her Place ID is known (Business Profile → "Ask for reviews").
4. **Facebook page URL.** Not captured, so it isn't linked.
5. **The lesion-removal clip** shows part of a male patient's face. Ignatius chose to include it (decision 4a). **Confirm she has the patient's consent to publish** before this goes live on her own domain.
6. **The 10.5k "supplements" clip** shows a different hairstyle and pink scrubs. It was included on the assumption that it's her (same room as the 24.7k clip). Confirm.
7. **Barrier Repair Treatment** bullets are generic, because no poster details it.
8. **Calendly availability** is Saturdays only right now, so the site doesn't promise specific days.

---

## Technical

- Static HTML/CSS/JS. No framework and no build step at runtime. The pages are generated by `build/build.py`, which sits outside the repo in the client folder, so the shared header, footer and CTAs never drift. **To edit copy, change `build.py` and re-run it**, or edit the HTML directly if the generator isn't to hand.
- **Progressive enhancement:** an inline script adds a `js` class to `<html>`, and reveals and the splash only engage with it. The splash shows once per session.
- **Reveal failsafe:** a `visibilitychange` handler plus a 4-second timer, because IntersectionObserver doesn't fire in hidden tabs.
- **Smart sticky header:** hides on scroll down, returns on any scroll up. No `backdrop-filter`. It's transparent over the home hero.
- **3D tilt** on cards applies only to fine-pointer devices and respects reduced motion.
- **WCAG AA:** every text/background pair was checked numerically. The lowest passing pair is gold-ink on mist at 5.63:1.
- **Map:** a keyless embed (`maps?q=lat,lng&output=embed`). There's no API key to restrict.
- **Schema.org:** `MedicalBusiness` + `HealthAndBeautyBusiness` JSON-LD on the home page, with name, address, geo, phone, hours, founder and sameAs. Ratings and reviews are **deliberately not** marked up.
- **QA (26 Sep 2026):** Playwright at 390px and 1440px on all 7 pages. No console errors from the site itself, no 404s, no horizontal overflow. WebGL confirmed live at both widths. Screenshots are in `build/shots/`.
- **Privacy:** no forms, analytics or cookies on the site itself. There's a one-line disclosure in the footer and on the contact page. Calendly is named as a third party.

## Structure

```
storyfront-dr-norah-aesthetics/
├── index.html  treatments.html  about.html  films.html  reviews.html  contact.html  404.html
├── og-image.jpg (1200×630)  sitemap.xml  robots.txt  PROJECT-CONTEXT.md
├── assets/   site.css  site.js  hero3d.js
├── images/   logo-light.png  logo-dark.png  lotus-*.png  favicon*.png  apple-touch-icon.png
│             clinic-sign.jpg  clinic-room.jpg  clinic-tray.jpg
│             posters/ (13 film thumbnails)
└── videos/   13 mp4s
```

## Deploying

- **Repo:** https://github.com/Ignatius-Kimeu/storyfront-dr-norah-aesthetics (public, main/root)
- **Live URL:** https://ignatius-kimeu.github.io/storyfront-dr-norah-aesthetics/

If a custom domain is bought later, change `BASE` in `build/build.py` and re-run it, which updates every canonical, og:url, og:image and twitter:image, plus the JSON-LD URL and `sitemap.xml`. Then set the domain in the repo's Pages settings.
