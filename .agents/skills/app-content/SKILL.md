---
name: app-content
description: Use for any content work in this app - researching, writing, extending, correcting or reviewing its competencies, chapters, pages, rounds, questions, exercises, figures, terms or sources. This app's own content decisions; they take precedence over the generic lernapps content skills. Load it before you change any content.
---

# Content guide of this app

Explainer "Der Erste Weltkrieg" (de, en), strand `geschichte/weltkrieg-weimar`, repo lernapps/geschichte-erster-weltkrieg, Epic lernapps/apps#546, issue #519.

## Curriculum

Geschichte, Sekundarstufe I (Stufen 7-8 intern; no grade in learner texts). Orientation: Lehrpläne HE, BY, NW via `.vibe/research-geschichte.md` in lernapps/apps; the learning map `https://lernapps.net/apps/map/geschichte.json` decides.

## Competencies

- Chapter `weg-in-den-krieg`: `buendnisse` (buendnisse-und-wettruesten), `julikrise` (julikrise-1914); recap page `wiederholung` (imperialismus).
- Chapter `krieg-der-maschinen`: `stellungskrieg` (stellungskrieg), `heimatfront` (krieg-und-zivilbevoelkerung), `erinnerung` (erinnerung-an-den-ersten-weltkrieg); recap `wiederholung` (industrialisierung-deutschland, spuren-der-vergangenheit).
- Chapter `frieden`: `russische-revolution`, `epochenjahr-1917`, `versailler-vertrag`, `neuordnung` (neuordnung-europas-1919); recap `wiederholung` (sozialismus-und-kommunismus, was-ist-eine-revolution).
Exercise ids are on each page (section `uebung`).

## Content structure

Each content page: section `einstieg` (first page of a chapter starts with `ZeitstrahlAnzeige`, then a bold "Leitfrage"), material sections (source as `quote` plus `table` Quellenkärtchen, drawings as `figure`/`labelled-figure`, maps with `KarteAnzeige`), section `uebung` with 3-5 exercises. Definitions only once per app (glossary). Recap pages have text only.

## Terminology

"Dreibund", "Entente", "Anlass" and "Ursache" (not "Schuld" for causes), "Heimatfront", "Stellungskrieg". No grade level in texts. Addressed with "du" / "you". Violence factual, no graphic images.

## Exercise patterns

`matching` (camp, perspective, source/retelling), `ordering` without any number in the options (Julikrise, Russia 1917), `single-choice`/`multiple-choice` (cause, judgement with reasons), `true-false`, `number` (ultimatum 48 hours, army 100000). Judgement exercises accept an answer that names both views.

## Figures

Historical images are originals (photos, painting, cartoon, poster, field post card) in `src/images/*.jpg`, delivered with `nachweis.yaml` (branch `vorgaben`, `bilder/geschichte-erster-weltkrieg/`), shown as `figure` with source, author, licence; they are captioned as source or retelling. Own SVGs only for schemas: `buendnisse-1914`, `kriegsbeginn-1914`, `schuetzengraben` (cross-section); no text in the SVGs, labels via `labelled-figure`. Missing originals (ration card, war memorial, no man's land, German poster, Petrograd) are described in text only. Maps: `src/data/europa-grundkarte.yaml` (copy from the G-02 template, Natural Earth) and `weltkrieg-gebiete.yaml`/`weltkrieg-orte.yaml`: areas built from today's country borders plus own cut lines (rough, marked as a drawing). Pattern 1 = Central Powers/losers, 2 = Entente/winners, 3 = neutral/other, 4 = new states, 5 = Soviet Russia. Components `ZeitstrahlAnzeige` and `KarteAnzeige` are copies from the epic's G-01/G-02 (origin in file head). Short bar name on the timeline (years only) because of the known overflow at the right edge.

## Sources

Letters of Karl, Anna and Louis are invented ("erfunden"), based on field post letters; they are retellings. Real words only from public-domain sources: Wilhelm II, speech from the throne 4 Aug 1914; Scheidemann 12 May 1919 (shortened). Facts: LeMO (DHM), bpb, Lernlandkarte. Unchecked: exact map borders, number of casualties (not given).

## Adding a chapter or round

1. Add the chapter folder with `chapter.yaml`, list it in `src/app.yaml` `chapters`.
2. Start with a recap page for prerequisites, then one page per competency of the map with `competencies:`.
3. Use the patterns above, drawings in `src/images/`, gebiete in the data file, `npx vp check --fix`, `npx --no -- lernapps check`, commit.
4. Next increments (Weimar chapters of the same strand) are issue #520.

## Rules learned from mistakes

- `matching`: the right-hand entries must be unique; use distinct answers, not repeated camp names.
- `table`: header cells and row-header cells must not be empty and need `{ de, en }` maps.
- `quote` and `figure` with `image` need `source`, `author` and `licence`; the image path is `images/<name>.svg`.
- The timeline component's bar name must be short (years only), else it overflows at the right edge.
