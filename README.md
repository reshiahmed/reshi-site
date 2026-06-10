# reshi-site

Global Claude Code skill. Builds a complete, production-ready, **multilingual** one-page business website end-to-end — React + Vite + Tailwind, flat editorial style.

Consolidated skill: replaces the old `reshi-site`, `reshi-site-build`, and `reshi-site-pro`. This is the single source of truth.

## What it does

Takes a business from "here's their online presence" to a deployable, multilingual one-pager:

1. **Discover** — scrapes provided URLs (website, Google Maps/GMB, Instagram, Facebook) and extracts name, services, hours, contact, brand colors, reviews, photos, video, and primary language.
2. **Gap-fill** — asks structured questions for whatever scraping missed, including language plan.
3. **PRD** — writes `PRD.md` (sections, brand, button language, i18n plan), stops for approval.
4. **Build** — rule-based section selection (hero, trust strip, video, USP, services, gallery, reviews, FAQ, process, location, contact, footer). Bespoke button language per site. Mobile-first. i18n scaffolded first.
5. **Assets** — drops local placeholders + writes `ASSETS.md` with ready-to-paste ChatGPT/Midjourney prompts for logo, hero, and service images.

Includes a built-in optimized 4-column mobile-first footer spec — no external dependencies.

## Multilingual (built in, non-negotiable)

Every site ships in **English + Arabic + Turkish** at minimum, with:
- A visible language switcher (navbar + mobile menu) — collapsed to the current locale, dropdown on click, native language names, instant switch.
- Lightweight typed React i18n context — `en/ar/tr` dictionaries, `useT()` hook, no heavy deps.
- Full **RTL** for Arabic — `dir`/`lang` set on `<html>`, mirrored layout via logical utilities + Tailwind `rtl:` variants, Arabic-capable font.
- Persisted locale choice (`localStorage`), Turkish diacritics verified, no hardcoded user-facing strings.
- AI translations flagged in `TODO.md` for native-speaker review.

## Inputs

Whichever the user has:
- Existing website URL
- Google Maps / GMB URL
- Instagram handle
- Facebook page
- Other links (Yelp, LinkedIn, etc.)

Plus answers to gap-fill questions (target audience, primary CTA, USPs, brand direction, languages).

## Outputs

At project root: `discovery.md`, `PRD.md`, `ASSETS.md`, `TODO.md`.

Code:
- `src/App.tsx` (wrapped in `LanguageProvider`) + section components
- `src/i18n/` — `en.ts` / `ar.ts` / `tr.ts`, `LanguageProvider`, `useT()`, `LanguageSwitcher`
- `src/constants/data.ts` — locale-agnostic data (asset paths, phone, map, socials, hex)
- `src/assets/` — placeholders ready to swap
- Tailwind config with PRD brand colors + Arabic font family
- Footer per built-in Footer Spec

Running `npm run dev` boots a working multilingual site.

## Scope

One page only. Multi-page, blog, ecommerce, backend forms — out of scope, logged in `TODO.md`.

## Invoke

Say "build a site for X", "new client website", "make a landing page for this business", or share a business URL / GMB / Instagram.
