---
name: reshi-site
description: Generate a complete, production-ready, MULTILINGUAL one-page business website end-to-end in React + Vite + Tailwind, in a flat editorial style. Full workflow - analyze the client's existing footprint (website, Google Maps/GMB, Instagram, Facebook) by scraping URLs, ask structured follow-up questions to fill gaps, produce a PRD, build the site rule-based on available assets (video, gallery, reviews, FAQ), ship it in English + Arabic + Turkish (minimum) with a language switcher and full RTL support, drop a placeholder image pipeline with ready-to-paste asset prompts, and finish with an optimized mobile-first footer. Use when the user says "build a site for X", "new client website", "make a landing page for this business", or shares a business URL / GMB / Instagram and asks for a site.
---

# Reshi Site

Take a business from "here's their existing online presence" to a deployable, **multilingual** one-page React + Vite + Tailwind site — discovery, PRD, build, i18n, assets, and footer, in one skill. Single page only.

This skill is **fully self-contained**. Do not browse, read, grep, or reference any external website, portfolio, or repo for inspiration. The Design Language, i18n Spec, and Footer Spec below are the only sources of truth.

**Every site this skill builds is multilingual.** English, Arabic, and Turkish are the baseline minimum, with a visible language switcher and correct RTL rendering for Arabic. This is non-negotiable — see the i18n Spec.

---

## Workflow (5 phases, in order)

### Phase 1 — Discover
Ask the user upfront for whichever they have:
- Existing website URL
- Google Maps / Google Business Profile URL
- Instagram handle
- Facebook page
- Any other links (Yelp, TripAdvisor, LinkedIn)

Then fetch and analyze each provided URL with WebFetch. Extract:
- Business name, tagline, category
- Services / products / menu
- Hours, phone, address, email
- Existing brand colors (note hex codes — do not invent)
- Tone of voice (formal vs casual, language) — **note the primary language the business operates in**
- **Reviews — import real ones from Google Maps (target ~12).** From the Google Maps / Business Profile URL, pull up to **12 real reviews verbatim** — author name, star rating, the review text, and date if visible. WebFetch the place URL (and its `?hl=en` / sorted-by-newest variant); Google Maps reviews are often JS-rendered and not in static HTML, so if WebFetch returns no review text, fall back to driving the browser via the **`kimi-webbridge`** skill to open the Maps reviews panel and read them. Keep the highest-rated/most-relevant 6–12, store verbatim with rating + author in `data.ts`. If none can be retrieved, ask the user to paste 3+ or use clearly-labeled placeholders. Never invent reviews.
- Existing logo (note if usable or needs regeneration)
- Photos available (count + subjects), video (promo/drone/process)

Output `discovery.md` summarizing findings. Mark anything inferred vs scraped.

### Phase 2 — Gap-fill interview
Identify what's missing for a complete one-pager. Ask the user **only what's missing** with AskUserQuestion. Typical gaps:
- Target audience
- Primary CTA (call, book, quote, visit, buy)
- 3 unique selling points
- Service area / radius (local businesses)
- Social proof preference (reviews, logos, photos)
- Color direction (keep existing, refresh, full rebrand)
- **Languages** — confirm the default language and any beyond the EN/AR/TR baseline. Ask whether the client will supply professional translations or accept AI translations flagged for review.

Do not ask what you already scraped. Max 4 questions per round.

### Phase 3 — PRD
Write `PRD.md` at project root:
1. Business summary (1 paragraph)
2. Target audience
3. The **single primary CTA** (one goal, one label, repeated site-wide) — **and the conversion-modal goal type** (free trial / quote / booking / call / info) per the Conversion modal spec, plus the close target (WhatsApp / mailto / Formspree / tel). No secondary CTAs — the only other button anywhere is `Call now`.
4. Section list with purpose (use the Section Decision Rules below)
5. Brand direction (colors as hex, typography pair, mood words, **button language** — tile/tag/marker/stamp/plate, and the **bespoke signature element** unique to this site)
6. **Languages + i18n plan** — default locale, full locale list (minimum `en`, `ar`, `tr`), Arabic-capable font choice, translation source (professional vs AI-flagged)
7. Asset inventory (exists vs needs generation)
8. Tech stack (fixed: React 18 + Vite + TypeScript + Tailwind)
9. Out of scope (other pages, blog, ecommerce — say so)

**Stop. Show PRD. Get approval before building.**

### Phase 4 — Build
Decide the section list from the rules table, pick the button language + bespoke signature, then build per the Design Language, i18n Spec, and File Layout below. Do not improvise. All user-facing copy goes through the i18n layer from the first component — never hardcode strings, never retrofit i18n at the end.

### Phase 5 — Asset prompts + placeholder pipeline

**Real assets first — generation is the fallback.** If the user supplied a logo, photos, or video (or they were scraped in Phase 1), **use them**: copy into `src/assets/`, wire the paths into `data.ts`, and skip generating those slots. The supplied logo goes into navbar + footer + favicon as-is (ask before regenerating an existing logo — never silently replace it). For the hero, pick the **best supplied photo** — sharp, on-brand, room for the headline — crop it to the 16:9 / 9:16 pair instead of generating one; only generate when nothing usable exists. `ASSETS.md` marks each slot `provided` vs `generate`.

Every remaining (non-provided) image slot gets:
1. A local placeholder (flat-color SVG with the label baked in, e.g. `<svg><rect fill="#1a1a1a"/><text>HERO 1920x1080</text></svg>`). Never hotlink to placeholder services.
2. An entry in `ASSETS.md` with file path, exact dimensions, a ready-to-paste ChatGPT/Midjourney prompt, and a shared aesthetic line repeated across every prompt for consistency.

**Logo prompt template:**
> "Minimal flat vector logo for **{business name}**, a {category} in {city}. Style: {style words from PRD}. Solid colors only — no gradients, no glow, no 3D bevel. Color palette: {hex codes}. Works on dark and light backgrounds. Square, transparent background. No text artifacts."

**Hero background image — generate via the `chatgpt-image` skill, BOTH crops, same scene:**

Generate the hero photo by invoking the **`chatgpt-image` skill** (browser-driven, no API key — it drives the user's logged-in ChatGPT session and downloads the file to disk). Render the **16:9 desktop** crop first, then in the **same chat** ask it to recompose that image as the **9:16 mobile** crop so subject, palette, and lighting stay identical (don't generate two unrelated photos).

After generation:
- **Report the saved file path** for each crop so the user can find/verify it (e.g. `src/assets/images/hero-desktop.jpg`, `hero-mobile.jpg`). Wire that exact path into `data.ts`.
- **If the image can't be retrieved/downloaded automatically** (WebBridge not ready, download still pending, no file on disk yet): **sleep ~2 minutes**, then re-check the download folder once. If still missing, stop auto-retrying — keep the SVG placeholder in place, tell the user the prompt + target file path, and instruct them to download it manually into that path. Never block the build on a missing hero image.

Keep the same prompts below regardless of generator.

Desktop — `hero-desktop.jpg`, **16:9** (1920×1080):
> "Real documentary-style photograph of {scene tied to business}. Natural light, {time of day}. Wide **16:9** with negative space on the {left/right} for an overlaid headline. Color grading: {palette}. No watermarks, no text, no stock-photo polish, no lens flare, no shallow-depth AI-rendered look."

Mobile — `hero-mobile.jpg`, **9:16** (1080×1920):
> "Same scene and subject as the desktop hero — {scene tied to business}, natural light, {time of day}, color grading {palette} — recomposed as a **vertical 9:16** portrait frame with negative space at the {top/upper-third} for an overlaid headline. Identical palette and mood. No watermarks, no text, no stock-photo polish, no lens flare."

Keep both crops the same scene/subject/palette so the photo doesn't change between viewports. Serve via `<picture>` (mobile `9:16` source under `media="(max-width: 767px)"`, desktop `16:9` as default), hero `fetchpriority="high"`, all other images lazy.

`ASSETS.md` ends with a checkbox list of every asset needed.

---

## Section Decision Rules

| Section | Include when |
|---|---|
| **Hero** | Always |
| **Video** | Client has brand/promo video, drone footage, or process footage |
| **Services / Products** | Always |
| **Gallery** | 4+ photos available — pick the layout by purpose (see Gallery layouts below) |
| **Reviews** | **Always — mandatory** (min 3, ideally 6, up to ~12 imported real from Google Maps — see Discover). Card anatomy: **identity leads** — name + role/tag at the top-left, the quote-mark glyph top-right, hairline divider, then the quote body below. Not the old "quote-mark top-left → quote → name at the bottom" stack — leading with who-said-it scans faster and shrinks card height. |
| **FAQ** | Buying objections exist: medical, legal, multi-tier pricing, technical service |
| **Process / How it works** | Service business with non-obvious workflow |
| **About / USP (recap)** | Always — 3 value props, placed **after Reviews, directly before the Final CTA**. It's the objection-killing recap of "why us" once the proof has landed: reviews prove it, USP summarizes it, Final CTA asks. Section order is fixed: Hero → Services → (Video/Gallery/Process/FAQ) → Reviews → USP → Final CTA. |
| **Final CTA close** | Always — **instead of a contact section.** No contact form, no "drop us a line" block. A short full-width closing band: one outcome-restating line + the primary CTA (opens the conversion modal) + `Call now` beside it. Contact details (phone, address, hours, socials) live in the Footer only. |
| **Footer** | Always — use the Footer Spec below; holds the contact details (phone, address, hours, map, socials) |

If a section has no real content, **omit it**. Do not fill with placeholder filler.

---

## Hero rules (conversion-focused)

Hero must hit all of:
- **H1** — the outcome the customer gets, not what the business does. ("Drive-in service in 30 minutes" beats "We are a car wash company")
- **Sub** — one sentence: who it's for + key differentiator
- **Primary CTA** — the one site-wide action (opens the conversion modal), beside a `Call now` button. No third/secondary button.
- **Trust signal in or under hero** — star rating + count, years operating, license/certification, or recognizable logos
- **Visual** — real photo, video, or flat brand illustration. Never a gradient background. Never a stock-feeling cosmic blob. Never a 3D Spline scene.
- **Background hero image (default visual).** Bring the hero to life with a full-bleed background image behind the copy — generate **two crops of the same scene**: a **16:9** for desktop/tablet and a **9:16** for mobile (don't letterbox a 16:9 on a phone). Serve them with `<picture>` + a `media="(max-width: 767px)"` source so each viewport gets the right framing. The hero image is `loading="eager"` / `fetchpriority="high"` (it's LCP); only it skips lazy-loading. Both crops share one scene, palette, and subject so switching viewports doesn't change the photo.
- **Legibility scrim, never a gradient.** When copy sits over the background image, lay a **solid** semi-transparent ink layer for contrast (`bg-ink/40` / `bg-black/45`), or a flat color block holding the text — never a `bg-gradient-*` scrim. Reserve negative space in the prompt (left in LTR, right in RTL) so the headline lands on a calm part of the image.

Copy tone matches what was scraped. Never impose generic SaaS voice on a butcher shop. Hero copy must read naturally in **all** locales — write the H1 short enough that the Arabic and Turkish translations don't overflow the layout (German-test it: assume ~30% longer).

### Hero mobile sizing (must not overflow — common failure)
A blown-up H1 and edge-clipped body on a 375px phone is a bug, not a style. Enforce:
- **H1 caps on mobile.** Start small and scale up, never the reverse: `text-3xl sm:text-4xl md:text-6xl` (≈30→36→60px), `leading-[1.05]`, `text-balance`. Don't ship a mobile H1 above ~40px. If a long word still overflows, allow `[overflow-wrap:anywhere]` / `hyphens-auto` — never let a word push the viewport wider.
- **Body respects the container.** Hero `<p>` is `text-base md:text-lg`, `max-w-prose`/`max-w-[60ch]`, and lives **inside** the container padding (`px-5 md:px-8`). The clipped-on-both-sides paragraph means content is escaping the padded container — fix the wrapper, don't shrink the font to hide it.
- **Buttons stay inside the gutter.** CTAs are **full-width within the container** on mobile (`w-full`), stacked with `gap-3`, **not edge-to-edge bleed** past the screen. Use the PRD button language — do **not** default to full-pill `rounded-full` (that violates the button rules); pill is brand-justified only.
- **No horizontal scroll, ever.** The hero must not introduce sideways scroll in any locale. Guard the page with `overflow-x-hidden` on the root and verify at 375px in EN/AR/TR.

---

## Conversion is the point of the build (read first)

This skill builds **conversion-focused** sites. The entire layout exists to move one visitor from landing → trust → action with the **least possible friction**. Every section either builds trust or removes a reason not to act; if a block does neither, cut it. The single conversion path is: **hero promise → proof (reviews + gallery + services) → answer objections → CTA → modal close.** Optimize that path on every build — fewer fields, fewer clicks, fewer decisions, one obvious next step per screen.

## Conversion modal (CTA → lead capture) — always built, goal-driven

Every primary CTA on the site (hero, services, contact, footer) opens **one shared conversion modal** — not a jump to a section, not a bare `mailto`. The modal is the site's closing mechanism. **Trust is built on the page (hero signal, reviews, gallery, services) — NOT inside the modal.** By the time someone clicks the CTA they're already convinced; the modal must not re-sell them. **No trust block, no stats, no testimonial, no proof line inside the modal.** Its only job: collect the bare minimum (name, then send) and fire it to WhatsApp. Just guide the click to a sent message.

### Exactly two buttons everywhere — the one CTA + Call now
The site has **only two buttons, repeated at every decision point**: the **single primary CTA** (opens the conversion modal) and a **`Call now` (`tel:`)** button directly beside it — hero, navbar, contact, footer, **and inside the modal itself**. No other buttons, no secondary/tertiary CTAs, no "view services / watch video" buttons competing with them. Some visitors will never fill a form; give them a zero-friction one-tap call at every decision point. Pattern: primary action (opens modal) as the filled button, `Call now` as the outline/hairline button immediately beside it. The `tel:` value stays LTR in RTL. **No sticky bottom CTA bar on mobile** — it hogs the viewport and breaks the smooth feel; in-flow CTAs at every section are enough. On call-goal sites `Call now` may be the primary.

**Call confirmation (on-screen, themed).** `Call now` does not fire `tel:` directly. Clicking it opens a small on-screen confirmation styled in the site theme (same button language, colors, type — a `CallConfirm` popover/bottom sheet, not `window.confirm`): business name, the phone number large and tappable, a filled "Call <number>" confirm button (the actual `tel:` link) and a quiet cancel. Closes on cancel, outside click, and `Escape`. All copy from `t.call.*`; the number stays LTR (`dir="ltr"`) under RTL. One shared component; every `Call now` button site-wide routes through it.

### Goal type (set in PRD, derived from the primary CTA)
Pick **one** primary goal; it sets the modal's headline, fields, submit verb, and success action. There is only this one goal — no secondary CTAs opening alternate presets.

| Goal | Use when | CTA label | Core fields (keep minimal) | Close / submit target |
|---|---|---|---|---|
| **Free trial** | Gyms, studios, classes, SaaS | "Start free trial", "Claim free week" | Name, phone, goal/interest, preferred time | WhatsApp `wa.me` or Formspree → success: "We'll text you to book your first session" |
| **Quote / estimate** | Contractors, services, B2B jobs | "Get a quote", "Request estimate" | Name, phone, service needed, short message | WhatsApp / mailto / Formspree → success: "We'll send your quote within Xh" |
| **Booking** | Restaurants, salons, clinics, appointments | "Book now", "Reserve" | Name, phone, party size/service, date+time | WhatsApp / booking link → success: confirm + "Open WhatsApp" button |
| **Call / contact** | Local trades, agencies, general | "Get in touch", "Request a callback" | Name, phone, reason, best time to call | `tel:` shortcut + WhatsApp/mailto → success: "We'll call you back" |
| **Info / download** | High-consideration, info-gated | "Get pricing", "See the menu/brochure" | Name, email, interest | mailto/Formspree → success: deliver/link the info |

### The modal flow — just collect → send (no trust step)
A short title that names the action, the minimum fields, one send button. **No trust/stats/proof inside** — that lives on the page. One screen, no wizard:

1. **Title** — restate the action only ("Start your free week", "Get your quote", "Book a table"). One short subtitle max, telling them what happens next ("Add your name, we'll text you on WhatsApp"). No proof, no star ratings, no "join 200+".
2. **Fields** — the minimum to follow up: often just **name + phone** (a goal-specific field only if genuinely needed — e.g. service or date). Chips/select over typing. Pre-fill from `initialData` when opened from a specific card.
3. **Send** — one primary button, verb matching the goal ("Send on WhatsApp", "Start free trial"). On submit, open **WhatsApp `wa.me/<number>?text=<prefilled summary>`** (default — highest answer rate; mailto/Formspree where WhatsApp isn't used; `tel:` for call goals). Then show a short **inline success state** — "Sent — we'll reply on WhatsApp" + an "Open WhatsApp" / "Call now" button + a reset link.

### Friction rules (the modal must be effortless)
- **Ask the absolute minimum.** Name + phone is the baseline; add **one** qualifying field at most. Every extra field drops conversion — if it isn't needed to follow up, cut it. Email is optional when a phone is captured.
- **Taps over typing.** Interest / service / experience / time / party-size are **chip or select** rows (the SASK pattern), not free-text. Prefill from `initialData` when opened from a specific card so a field is already answered.
- **No dead ends, no nags.** Autofocus the first field on open. Inline, forgiving validation (only block on a genuinely missing phone) — never a wall of red. Keep the submit button enabled and explain inline. Show progress if multi-step ("Step 1 of 2").
- **`Call now` always inside the modal too** — header or beside submit — so a hesitant visitor can bail the form and still convert by phone in one tap.
- **One screen, one decision.** A single short screen — title, fields, send. No trust block, no proof, no stats inside. Only split into steps if fields genuinely exceed ~4.

### Behavior & accessibility
- Single shared component (`ConversionModal`) with a `goal` prop and optional `initialData` (e.g. preselect a service when opened from a service card). Open state lifted to `App` or a small context so any CTA can trigger it.
- Overlay click + ESC + close button all dismiss (`onClick={onClose}` on overlay, `stopPropagation` on the panel — the SASK pattern). **Lock body scroll while open.** Focus moves into the modal on open, returns to the trigger on close; trap focus; `role="dialog"` + `aria-modal="true"` + labelled title.
- **No backend in v1** — submit goes to WhatsApp / `mailto:` / a Formspree placeholder endpoint, exactly like the rest of the skill. Never invent a server.
- Fire analytics on **open** and on **submit** (`source` = which CTA opened it) so conversion can be measured.

### Mobile & i18n
- On mobile the modal is a **full-screen sheet** (or bottom sheet), not a tiny centered card — fields and the submit button must be reachable without zoom, tap targets `min-h-11`. Keep the trust line and submit visible without long scroll.
- All modal copy, field labels, placeholders, chip options, and success text come from `t.modal.*` — nothing hardcoded. The modal mirrors under `dir="rtl"`: overlay alignment, close button side (use logical `end-*`), and chip rows flip; phone/number inputs and the `wa.me`/`tel:` values stay LTR (wrap in `dir="ltr"`).
- Prefill the WhatsApp/mailto body from the collected fields in the active locale so the business receives a readable lead summary.

This modal is **mandatory** and is the site's **only** lead-capture form — there is no contact section or static contact form. Every CTA across the page (hero, sticky bar, services, final CTA band, footer) routes through this modal or `Call now`. Contact details live in the footer.

---

## Gallery layouts (choose by product + purpose)

When a Gallery is included (4+ photos), pick the layout that fits what's being shown. These mixed-size grids look best on **desktop**; on mobile they collapse to the swipe carousel from the Mobile section. All keep the flat editorial rules — solid fills, hairline gaps, no shadows, no gradients. Use logical spacing so they mirror in RTL.

| Layout | Use when | Build |
|---|---|---|
| **Masonry** | Mixed-orientation photos, varied heights — portfolios, real estate, photographers | CSS `columns-2 md:columns-3 lg:columns-4` with `break-inside-avoid` items, or a grid with `row-span` from intrinsic ratio. Items keep native aspect ratio. |
| **Collage grid** | Creative/brand storytelling, a few hero shots + supporting ones | Explicit `grid-cols-6` with hand-placed `col-span`/`row-span` so 1–2 images go large and the rest fill around them. Designed, not auto. |
| **Bento grid** | Product/feature showcase, studios, Apple-style different-sized blocks (cells may mix photo + a stat or label tile) | `grid-cols-4 auto-rows-[…]` with varied `col-span`/`row-span`, uniform gap, `rounded-none`/subtle radius, flat fills. **This is the only allowed bento use** — a gallery treatment, never the page skeleton. |
| **Image mosaic** | Mostly uniform photos as tiles — food, gyms, salons, before/after, menus | Even `grid-cols-3 lg:grid-cols-4` of equal `aspect-square` tiles, tight `gap-1`/`gap-2`, like a tiled wall. |

Decision: photography-led & varied sizes → **masonry**; deliberate art direction → **collage**; product/feature blocks (incl. mixed content tiles) → **bento**; lots of similar photos → **mosaic**. When unsure, mosaic is the safe default. Lightbox on click is optional; keep `loading="lazy"` on all but the first row. On mobile, all four collapse to the horizontal swipe carousel (one card peeking the next) — these mixed-size grids are a desktop enhancement, not a mobile pattern.

---

## Multilingual (i18n) Spec — built in, non-negotiable

Every site ships in **at least** English (`en`), Arabic (`ar`), and Turkish (`tr`), with a visible language switcher and correct right-to-left rendering for Arabic. Build i18n in from the first component — do not bolt it on at the end.

### Locale model
- Locale codes: `en`, `ar`, `tr` (extend if the PRD lists more). Default locale comes from the PRD (usually the business's primary operating language).
- **No hardcoded user-facing strings anywhere.** Every label, heading, button, alt text, form placeholder, and footer line resolves through the translation layer.
- Persist the chosen locale to `localStorage` under a single key (e.g. `locale`). On first load, read `localStorage` → else the browser `navigator.language` if it matches a supported locale → else the PRD default.

### Implementation (lightweight, no heavy deps)
Use a small typed React context — do **not** pull in `i18next`/`react-i18next` for a 3-locale one-pager.

- `src/i18n/types.ts` — a `Locale` union (`'en' | 'ar' | 'tr'`) and a `Translation` shape derived from the English file so missing keys are compile errors.
- `src/i18n/en.ts`, `src/i18n/ar.ts`, `src/i18n/tr.ts` — one object per locale, identical key structure. English is the source of truth for the shape.
- `src/i18n/index.ts` — `dictionaries` map + `LOCALES` metadata (code, native label, `dir`).
- `src/i18n/LanguageProvider.tsx` — context holding `{ locale, setLocale, t, dir }`. `t` returns the current locale's dictionary. On `locale` change, an effect sets `document.documentElement.lang = locale` and `document.documentElement.dir = locale === 'ar' ? 'rtl' : 'ltr'`, and writes `localStorage`.
- `useT()` hook returns `{ t, locale, setLocale, dir }`. Components read copy as `t.hero.title`, etc. — typed, autocompleted, no string keys to typo.

### Language switcher (the visible requirement)
- A `LanguageSwitcher` component lives in the navbar (desktop) and inside the mobile menu overlay.
- Show native language names, not codes: **English**, **العربية**, **Türkçe**.
- **Collapsed by default — never list all languages at once.** The switcher shows only the current locale (e.g. `EN` plus a globe icon or chevron). One click/tap expands a dropdown (desktop) or expanding panel/bottom sheet (mobile menu) listing the other locales.
- Build it as a custom popover styled in the chosen button language, not a default `<select>` if avoidable. Min tap target `min-h-11`. Close on selection, outside click, and `Escape`; basic keyboard support (`aria-expanded`, arrow keys or focusable items).
- Active locale is visually marked inside the open menu (filled / underlined). Switching is instant — no reload, no flash; the menu closes after switching.
- Switcher must be reachable above the fold (in the nav), on both mobile and desktop.

### RTL (Arabic) — must actually work
- `dir="rtl"` is set on `<html>` when locale is `ar` (handled by the provider). Tailwind's built-in `rtl:` / `ltr:` variants then apply automatically off the `dir` attribute.
- **Prefer logical utilities** so layout flips for free: `ps-*`/`pe-*` (padding-inline), `ms-*`/`me-*` (margin-inline), `text-start`/`text-end`, `start-*`/`end-*` over `pl/pr`, `ml/mr`, `text-left/right`, `left/right`.
- Directional glyphs (arrows `→`/`↗` in the marker button, carousel chevrons, "back/next") must mirror in RTL — flip with `rtl:rotate-180` or swap the glyph, and verify they point the right way.
- Numerals, phone numbers, map embeds, and `tel:`/`mailto:` links stay LTR — wrap them in `dir="ltr"` spans where needed so they don't reorder inside Arabic text.
- The footer's 4-column grid, hero alignment, and nav must all read correctly mirrored. Screenshot Arabic and confirm.

### Fonts across scripts
- The serif/sans pair must cover **Latin + Turkish** (ş ğ ı İ ç ö ü — Inter, Fraunces, Playfair, Geist all do) **and Arabic**.
- Latin display fonts do not render Arabic. Load an Arabic-capable family and apply it when `locale === 'ar'` (set a `font-arabic` family on `<html dir=rtl>` or via a body class). Good pairings: **IBM Plex Sans Arabic**, **Noto Naskh Arabic** / **Noto Kufi Arabic**, **Cairo**, **Tajawal**. Pick one that matches the brand mood and load it via Google Fonts / `@fontsource`.
- Confirm Turkish diacritics render in the Latin font before declaring done.

### Translation content
- Translate all scraped/written copy into every locale. If the user supplies professional translations, use them verbatim.
- If translations are AI-generated, say so: mark them in `TODO.md` under "Translations to review" and recommend a native-speaker pass before launch. Never silently ship machine translation as final.
- Keep **proper nouns** (business name, place names) consistent across locales unless the client has an established localized name.
- Reviews/testimonials stay in the language they were written in by default (they're quotes) — optionally provide a translated version labeled as such. Decide per PRD.

### i18n acceptance
- [ ] `en`, `ar`, `tr` all render every section with real (or labeled-placeholder) copy
- [ ] Language switcher in nav + mobile menu — collapsed to current locale, expands on click, native names, active state, instant switch, closes on select/outside/Escape
- [ ] `<html lang>` and `<html dir>` update on switch; choice persists across reload
- [ ] Arabic renders RTL with mirrored layout, correct Arabic font, mirrored directional glyphs
- [ ] Turkish diacritics render correctly
- [ ] No hardcoded user-facing strings (grep the components — copy comes from `t.*`)
- [ ] Numbers / phone / map stay LTR inside RTL text

---

## Design Language (the only style reference)

### Core principles
- **Timeless, not trendy.** Designs must look correct in 2015, 2026, and 2035. Skip current-year design fads (gradient mesh, AI hero art, vibey blur, brutalist-for-its-own-sake, bento-as-a-meme). Reach for layouts and typography proven across decades of print editorial.
- **Flat editorial.** Magazine layout, not SaaS template. Generous whitespace, restrained color, type does the work.
- **No gradients. Anywhere.** No `bg-gradient-*`, no `from-`/`to-`/`via-`, no radial blobs, no glow, no glassmorphism, no neon. Solid fills only.
- **No AI slop.** No purple/blue cosmic backgrounds. No floating 3D orbs. No abstract swirls. No "Unlock the power of…" hero copy. No emoji in headings. No lorem ipsum committed.
- **Real content or omit.** A section with placeholder filler is worse than no section. If you don't have it, log to `TODO.md` and skip.
- **One bespoke signature per site.** Each build must have a single distinctive visual element derived from the brand — the button language, a custom divider mark, a unique type treatment, a numbered section system. No two sites built with this skill should look interchangeable.

### Color
- One ink (near-black, e.g. `#111111`)
- One paper (off-white or warm white, e.g. `#FAFAF7`)
- One brand accent from the client (real hex from their existing assets)
- Optional one muted surface neutral (e.g. `#F0EDE6`)
- Max four colors total. No tertiary palettes. No shade ramps beyond `100/500/900` for the accent.

### Typography
- One serif display + one neutral sans, both covering Latin + Turkish, paired with an Arabic-capable family per the i18n Spec. Examples: Fraunces + Inter, Instrument Serif + Geist, Playfair + Söhne. Load via `@fontsource` or Google Fonts.
- H1: serif, 48–72px desktop / 32–40px mobile, `leading-[1.05]`, `-tracking-tight`
- Body: sans, 16–18px, `leading-relaxed`
- Eyebrow labels: sans, 12px, `tracking-[0.18em]`, uppercase
- Max two Latin font families on the page (+ one Arabic family for the `ar` locale).

### Layout
- Container: `max-w-[1280px] mx-auto px-5 md:px-8`
- Section vertical rhythm: `py-14 md:py-28` — tighter on mobile; don't leave a near-empty screen of padding between sections.
- Grid > flex for multi-column. On desktop don't crowd columns under `gap-8`; on mobile tighten compact-card grids to `gap-3`/`gap-4`.
- Mobile-first always. Write `text-base` then `md:text-lg`, never the reverse.
- **Use logical spacing utilities** (`ps/pe`, `ms/me`, `text-start/end`, `start/end`) so the layout mirrors cleanly in RTL.

### Components
- **Buttons — bespoke per site, never default pills or rounded rectangles.** Pick one button language in the PRD and apply consistently across the whole site:
  - **Tile** — square / near-square (`aspect-square` or `aspect-[5/4]`), label stacked over a small icon or number, generous internal padding. Good for service businesses, studios, restaurants.
  - **Tag/chip** — `rounded-none` rectangle with a thin hover underline, eyebrow-style uppercase label. Good for editorial, fashion, journalism.
  - **Marker** — ink-filled rectangle with serif label and a leading arrow glyph (`→` / `↗`, mirror in RTL). Good for premium services, consultants.
  - **Stamp** — heavy slab with hard 2px border, slight offset shadow drawn as a sibling div (not `shadow-*`). Good for craft, food, makers.
  - **Plate** — wide pill (`rounded-full`) only for genuinely playful brands (kids, pets, fitness). Otherwise avoid.
  Min tap target `min-h-11`. No drop shadow. Hover = one-shade darker fill OR a hairline underline — not both. The chosen button language is the site's signature element unless the PRD specifies a different one.
- **Cards — or cardless, decide by business.** Default card is flat: `border border-ink/10` on paper, or solid surface fill. No drop shadow. No backdrop-blur. **But cards aren't mandatory** — for premium / editorial / minimal brands (architects, studios, fashion, fine dining, high-end services), prefer a **cardless** layout: content floats directly on the page with whitespace and hairline dividers doing the separation — no boxed wrapper around every item. Floating-element vibe: an icon/number, heading, and line of copy sitting on the background, columns split by `divide-x divide-ink/10` or just generous `gap`, not enclosed in borders. Choose per PRD mood — boxed cards for busy/local/utility businesses, cardless floating for restrained premium ones. Don't mix both patterns in the same section.
- **Images:** real photography preferred. Illustration must be flat vector — no 3D, no isometric SaaS scenes.
- **Icons:** monoline (Lucide), 1.5px stroke, `currentColor`. Never colored icon sets. Mirror directional icons in RTL.
- **Dividers:** 1px `border-ink/10` or whitespace.

### Motion
- Fade-up on scroll (10–20px translate, 400ms ease-out) for section entries. That's it.
- No parallax, no spring physics everywhere, no marquee unless brand-justified.

### Forbidden — catch yourself
- `bg-gradient-to-*`, `from-*`, `via-*`, `to-*`
- `backdrop-blur`, `drop-shadow-2xl`, glow shadows
- Animated gradient borders, neon outlines
- Cosmic/space/abstract hero backgrounds
- "Unlock", "Transform", "Elevate", "Revolutionize", "Empower" copy
- Emoji in headings or buttons
- Lorem ipsum
- 3D iconography (Spline, isometric SaaS, glassy 3D blobs)
- Stock-photo polish (everyone laughing into a laptop)
- Default rounded-md buttons or generic full-pill CTAs on every site
- Trend-of-the-year tropes (bento-as-the-whole-page-skeleton meme, AI-art heroes, blur fads) — note: a bento/masonry/collage/mosaic **gallery** is allowed per Gallery layouts; what's forbidden is bento as the page's structural gimmick
- Hardcoded user-facing strings (everything goes through i18n)
- Physical-direction utilities (`pl/pr`, `ml/mr`, `left/right`, `text-left/right`) where a logical one (`ps/pe`, `ms/me`, `start/end`, `text-start/end`) would mirror correctly in RTL

If you wrote any of the above, delete and redo.

---

## Footer Spec (built into this skill)

The footer is always the unified 4-column dark pattern below. Do not write a custom one. All footer copy goes through i18n; the grid must mirror correctly in RTL.

### Required structure
```
<footer> dark bg, border-top, py-10 sm:py-12
  container max-w-[1280px] mx-auto px-4 md:px-6
    grid grid-cols-2 gap-8 md:grid-cols-4 md:gap-10
      Col 1 (col-span-2 md:col-span-1): Brand
        - Logo + name (flex items-center gap-3)
        - Description paragraph (max-w-xs, text-white/60, text-sm)
        - Social icon row (w-9 h-9 or w-10 h-10 rounded-full border)
      Col 2: Navigate links
        - h4 uppercase tracking-widest text-[10px]/[11px] font-black
        - ul space-y-1 text-white/60 text-xs md:text-sm
      Col 3: Services OR Hours
        - same h4 + ul pattern
      Col 4 (col-span-2 md:col-span-1): Location
        - iframe h-24 md:h-32, lazy load, referrerPolicy="no-referrer-when-downgrade"
        - address text, "Open in Maps" link
    Bottom bar: mt-8 pt-6 border-t border-white/10
      - flex flex-col md:flex-row justify-between items-center gap-4
      - © year + brand on left, tagline/badges on right
      - text-[10px] uppercase tracking-widest text-white/30
```

### Footer mobile rules (footer-specific)
Whole-site density and carousel rules live in **Mobile optimization** below; these apply only to the footer grid:
- Use `grid-cols-2` on mobile, NOT `grid-cols-1` — keeps density.
- Brand and Map columns get `col-span-2 md:col-span-1`.
- Nav + Services stay as 2 columns side-by-side on mobile.
- Social icons: `flex flex-wrap gap-2`, min 36×36px tap targets.
- Font sizes: `text-xs md:text-sm` for links, `text-[10px] md:text-[11px]` for headings.
- Iframe height: `h-24 md:h-28` or `h-32` — never taller on mobile.
- Bottom bar: `flex-col sm:flex-row` so copyright stacks above tagline on small screens.
- Padding: `px-4 md:px-6`, `pt-6 md:pt-8 pb-4`.

### Styling tokens
- Background: `bg-[#050505]`, the PRD ink color, or matching dark site color
- Text muted: `text-white/60`
- Headings: `text-white font-black uppercase tracking-widest`
- Borders: `border-white/10` or `border-white/8`
- Hover: `hover:text-white` or `hover:text-accent`

### Footer checklist
- [ ] 4 columns on desktop, 2 columns on mobile
- [ ] Brand + Map columns span 2 on mobile
- [ ] Social icons ≥36px, wrap on overflow
- [ ] Map iframe has `loading="lazy"` and `referrerPolicy`
- [ ] Copyright bar uses border-top separator
- [ ] All link text reads `text-white/60` muted with white hover
- [ ] Uppercase tracking-widest section headings
- [ ] No fixed widths — everything fluid
- [ ] All footer strings come from i18n (`t.footer.*`), nothing hardcoded
- [ ] Grid + columns mirror correctly under `dir="rtl"`

---

## Mobile optimization (whole site, non-negotiable)

Mobile is the primary view. The test: **every section's essential information is graspable in roughly one phone screen (≤1.5 at most).** A visitor should understand a section at a glance, not after 4–5 thumb-swipes. If a section forces long vertical scrolling on a 375px viewport, it's wrong — compress it.

### Density — fight scroll fatigue
- **Compact cards on mobile.** Tighten padding (`p-4`, not `p-8`), shrink the type scale, trim copy. A card that's tall on desktop must not become a full-screen block on mobile.
- **Keep multi-column grids multi-column.** Do not reflexively collapse every grid to `grid-cols-1` — a single tall column is the #1 cause of endless scrolling. Default to 2-up on mobile, drop to 1-up only when content genuinely needs full width.
  - Services / products: `grid-cols-2 md:grid-cols-3 lg:grid-cols-4`
  - Any stats stay **inline** — a compact number+label row under the hero or within another section (`flex flex-wrap justify-center` or `grid-cols-3`, hairline dividers). **Never a standalone stats section, never one full-width card per stat.** On mobile keep it a tight strip (`grid-cols-3`, small type), not three stacked screens.
  - USP value props: `grid-cols-2 sm:grid-cols-3` with short cards — drop to `grid-cols-1` only when each prop is a real paragraph.
- **Smaller grids, more per view.** Prefer a dense grid of compact cards over a few oversized ones. Big hero-sized cards stacked vertically waste the viewport.
- **Icon cards go inline on mobile.** When a card pairs an icon with a heading/label (services, USP, features), the icon stacked *above* the text wastes vertical space on a phone. On mobile lay the icon and heading in a **row** (`flex items-center gap-3` / `gap-2`), then switch to stacked on desktop if the design calls for it (`md:flex-col md:items-start`). Keep the icon compact (`size-5`/`size-6`) and use logical gaps so it mirrors in RTL. Stacked-icon cards are a desktop choice, not the mobile default.
- **Tighten gaps and rhythm on mobile.** Card gaps `gap-3`/`gap-4` (not `gap-8`); section padding `py-12`–`py-14` (not `py-20`+). Don't stack loose line-height + heavy padding + tall cards — that combination is what turns one section into three screens.
- **Compact workflows.** Process / "how it works" steps go in a tight numbered row or 2-col grid on mobile, not one giant card per step.

### Carousels for repeating content
Long vertical stacks of similar items are the worst mobile pattern — 4–6 review cards stacked is 4–5 screens of scrolling. Use a **horizontal swipe carousel** instead.
- **Reviews: carousel, never a tall stack.** One card visible at a time (`1.1`–`1.2` peeking the next is good), horizontal snap scroll, dot indicators + chevron controls. Card = identity (name + role) top-left, quote glyph top-right (mirror to top-left in RTL), hairline divider, quote below — keeps cards short.
- Same pattern fits **gallery** and **long service lists** when they'd otherwise stack tall.
- Implement with native CSS scroll-snap — **no carousel library**:
  - Track: `flex gap-4 overflow-x-auto snap-x snap-mandatory scroll-smooth [scrollbar-width:none]`
  - Item: `snap-center shrink-0 basis-[88%] sm:basis-[45%]`
  - Controls ≥44px, dot indicators reflect the active card, swipe + tap both work.
- **RTL:** the track must read right-to-left in Arabic — flip item order / use logical scroll and mirror the chevrons (`rtl:rotate-180`). Verify swipe direction feels correct in `ar`.
- A carousel track is the **only** allowed horizontal scroll on the page — it must never make the whole page scroll sideways.

### Whole-site essentials
- Mobile-first Tailwind: write `text-base`, then `md:text-lg`.
- Tap targets ≥ 44px (`min-h-11`).
- **No sticky bottom CTA bar on mobile.** CTAs live in-flow (hero, sections, contact, footer); nothing fixed to the bottom edge eating viewport.
- Hero readable above the fold on a 375px viewport, with the CTA visible.
- Hamburger nav opens a full-screen overlay (language switcher inside) — never a cramped dropdown.
- **Navbar logo: prominent, never dominant.** Top-start logo sized so it reads clearly at a glance but does not inflate the navbar height or crowd the links/CTA — roughly `h-8` mobile / `h-9`–`h-10` desktop (`w-auto`), vertically centered, navbar total height stays in the `h-14`–`h-16` range. Never stretch the bar to fit a bigger logo; if the logo mark is too detailed at that size, use a simplified mark or mark+wordmark lockup instead.
- Images `loading="lazy"` except the hero; responsive `srcset` / `<picture>` for the hero.
- **Zero horizontal page scroll, in any locale including RTL** — the only exception is an intentional carousel track.

---

## File Layout (fixed)

```
src/
  App.tsx                   ← composes sections in order, wrapped in LanguageProvider
  main.tsx
  components/
    nav/Navbar.tsx          ← includes LanguageSwitcher (desktop + mobile menu)
    nav/LanguageSwitcher.tsx
    Hero.tsx
    Video.tsx               ← only if included
    USP.tsx                 ← 3-column value props; renders AFTER Reviews, right before FinalCTA
    Services.tsx            ← grid of cards
    Gallery.tsx             ← only if 4+ photos; carousel on mobile
    Reviews.tsx             ← horizontal swipe carousel on mobile, not a tall stack
    FAQ.tsx                 ← only if included
    Process.tsx             ← only if included; compact numbered row/2-col on mobile
    FinalCTA.tsx            ← closing band: outcome line + primary CTA (modal) + Call now; replaces a contact section
    ConversionModal.tsx     ← shared CTA lead-capture modal (goal-driven; trust→info→close)
    CallConfirm.tsx         ← themed call-confirmation popover/sheet; all Call now buttons route through it
    Footer.tsx              ← per Footer Spec above
    ui/                     ← Button, Card, SectionHeading, EyebrowLabel, Carousel, Modal
  i18n/
    types.ts                ← Locale union + Translation shape (from en)
    en.ts                   ← English dictionary (source of truth for shape)
    ar.ts                   ← Arabic dictionary
    tr.ts                   ← Turkish dictionary
    index.ts                ← dictionaries map + LOCALES metadata
    LanguageProvider.tsx    ← context, useT(), lang/dir/localStorage effects
  constants/
    data.ts                 ← locale-agnostic data (asset paths, hours, map URL, social links, hex)
  assets/
    images/                 ← local placeholders + final assets
    videos/
    logo.svg
  styles/
    globals.css             ← tailwind directives only
  lib/
    cn.ts                   ← className helper
```

All translatable copy lives in `src/i18n/*.ts`. `data.ts` holds only locale-agnostic data (image paths, phone, map embed URL, social URLs, color hex). Anything a human reads is a translation key.

### Tailwind setup
- `darkMode: 'class'`
- Extend `theme.colors` with `ink`, `paper`, `accent`, `surface` from PRD hex values
- Extend `fontFamily` with chosen serif + sans, plus an `arabic` family for the `ar` locale
- Custom container: `max-w-[1280px] mx-auto px-5 md:px-8`
- Plugins: only `@tailwindcss/forms` if a form exists
- `rtl:` / `ltr:` variants are built in off the `dir` attribute — no plugin needed

### index.html
- Load fonts via `<link rel="preconnect">` + `<link rel="stylesheet">` Google Fonts, or `@fontsource` — include the Arabic-capable family
- Set `<html lang>` and `<html dir>` to the **default** locale (the LanguageProvider updates both at runtime on switch)
- Set proper `<title>` and `<meta name="description">` from PRD (default locale)
- Favicon from the logo

---

## Build sequence
1. Read PRD (or run Phase 1–3 intake)
2. Decide section list from the rules table
3. **Pick the button language and bespoke signature element.** Document in `PRD.md`. Apply everywhere — never mix two button languages on one site.
4. **Scaffold the i18n layer first** — `Locale` union, `en/ar/tr` dictionaries with identical shape, `LanguageProvider`, `useT()`, `LanguageSwitcher`. English is the source of truth for keys.
5. Write `data.ts` with locale-agnostic data + asset paths
6. Build components in order: Navbar (+ switcher) → Hero → (others per rules) → FinalCTA → ConversionModal (shared, goal-driven; lift open state so every CTA opens it) → Footer (per Footer Spec). Wire every primary CTA (hero, sticky bar, services, final CTA band, footer) to open the modal, with `Call now` beside each. Every string comes from `t.*`.
7. Configure Tailwind theme with PRD colors + Arabic font family
8. Wrap `App.tsx` in `LanguageProvider` and compose sections
9. Drop local SVG placeholders for every image referenced
10. Ensure `ASSETS.md` checklist matches every asset path in `data.ts`
11. Run `npm install && npm run dev`. Report localhost URL.
12. Open in browser. Screenshot mobile (375px) and desktop (1280px) in **each locale**. Verify hero CTA above fold on mobile. Verify zero horizontal scroll. **Switch to Arabic — confirm RTL mirroring, Arabic font, mirrored glyphs. Switch to Turkish — confirm diacritics.**
13. **Grep the codebase for `gradient`, `from-`, `via-`, `to-`, `backdrop-blur`. If any match in your written code, remove.**
14. **Grep components for hardcoded user-facing strings — copy must come from `t.*`.**
15. Update `TODO.md` with anything skipped, including translations needing native review.

---

## Rules (non-negotiable)
- **Do not invent business facts.** Not scraped, not asked → `{{PLACEHOLDER}}` and add to `TODO.md`.
- **Every site is multilingual.** EN + AR + TR minimum, visible switcher, working RTL. No exceptions.
- **No hardcoded user-facing strings.** All copy flows through the i18n layer.
- **Footer is always the Footer Spec above.** Do not write a custom one.
- **Reviews mandatory.** If client has none, ask user for 3 or use clearly-labeled placeholders.
- **One page only.** Multi-page, blog, ecommerce — out of scope, logged in `TODO.md`.
- **No backend in v1.** The conversion modal submits to WhatsApp / mailto / Formspree placeholder.
- **AI translations must be flagged** in `TODO.md` for native-speaker review; never shipped silently as final.
- **Run `npm install && npm run dev` at the end. Report localhost URL.**

## Definition of Done
1. `discovery.md`, `PRD.md`, `ASSETS.md`, `TODO.md` exist at project root
2. `npm run dev` boots, zero console errors
3. Mobile 375px: hero CTA above fold, no horizontal scroll, no sticky bottom bar; each section's key info readable within ~1 screen, compact cards / 2-up grids (not all `grid-cols-1`), reviews in a swipe carousel not a tall stack
4. Desktop 1280px: matches design language proportions
5. Footer matches the Footer Spec (4-col desktop, 2-col mobile), all copy i18n'd
6. Every section renders real scraped data or a labeled placeholder (no lorem ipsum, no filler), in all locales
7. **i18n acceptance checklist passes**: EN/AR/TR all render, switcher works in nav + mobile menu (collapsed → expands on click), `lang`/`dir` update + persist, Arabic RTL + Arabic font + mirrored glyphs correct, Turkish diacritics correct, no hardcoded strings
8. `grep -rE "bg-gradient|from-\[|via-\[|to-\[|backdrop-blur" src/` returns zero matches
9. `ASSETS.md` checklist in sync with `data.ts` asset paths
10. `TODO.md` lists every placeholder + what's needed to finalize, including any AI translations pending native review
