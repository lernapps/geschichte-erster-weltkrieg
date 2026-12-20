---
# Read by the hooks, the review, the evals. Schema: @lernapps/tooling/guidance/plan-front-matter.v1.schema.json
# Written by `lernapps plan` and the hooks: never change a key or a value by hand.
archetype: explainer
phase: code
prePushFailures: 4
failedChecks: { app-content-guide: 4, checks-pass: 1 }
---

# Plan: geschichte-erster-weltkrieg, first version

<!--
For you, the assistant. The process is in AGENTS.md; this plan holds the method.
- You write only below Goal, Key decisions, Notes, Answers, Entry draft, Content method and Retrospective, in the
  creator's language. Delete the comment of a section once the section is filled.
- Work on the branch `work`, locally: push nothing before Commit.
-->

*Started 2026-12-20. Explore, Plan, Code, Commit.*

## Goal

Lernende ordnen den Ersten Weltkrieg ein: Wie Bündnisse und Wettrüsten Europa spalteten und die Julikrise 1914 zum Krieg führte, wie der Krieg mit Maschinen an Front und Heimatfront erlebt wurde und wie heute an ihn erinnert wird, warum 1917 ein Epochenjahr war und wie der Frieden von 1919 Europa neu ordnete. Leitquelle: Feldpostbriefe (erfunden, nach Quellen); Europakarte 1914 und 1919.


<!-- 1–2 sentences: what learners do, what they learn. -->

## Key decisions

- Archetyp `explainer`, Format 2, Strang `geschichte/weltkrieg-weimar` (Auftrag des Orchestrators, Epic lernapps/apps#546, Issue #519).
- Der Orchestrator ersetzt hier den Auftraggeber (Session session_016NmpwarY25x5gKKFt2Qstk): Er hat Ziel, Sprachen (de+en) und Umfang vorgegeben; Rückfragen entfallen, Checkpoints werden per Nachricht gemeldet.
- Komponenten nur G-01 `ZeitstrahlAnzeige` und G-02 `KarteAnzeige` (Kopie aus dem Branch `vorgaben`), keine eigene Komponente.
- Kein `scope`, kein `open-task` (nur Auswahl-, Reihen- und Zuordnungsübungen).


<!-- One line each: decision and reason. Archetype first. Your own choice without the creator: mark "(guess)". -->

## Notes

Strang `geschichte/weltkrieg-weimar`, Stufe 7-8 (intern).
Kapitel 1 Der Weg in den Krieg: Seite buendnisse-und-wettruesten, julikrise-1914; Recap: imperialismus.
Kapitel 2 Krieg der Maschinen: stellungskrieg, krieg-und-zivilbevoelkerung, erinnerung-an-den-ersten-weltkrieg; Recap: industrialisierung-deutschland, spuren-der-vergangenheit.
Kapitel 3 1917 und der Frieden: russische-revolution, epochenjahr-1917, versailler-vertrag, neuordnung-europas-1919; Recap: sozialismus-und-kommunismus, was-ist-eine-revolution.
Je Kapitel eine Sammel-Wiederholung (`recap`) am Anfang. Quellen: Lernlandkarte geschichte.json, Vorgaben im Branch `vorgaben`. Feldpost: erfundene Briefe (Karl, Anna, Louis) nach Quellenlage, mit Marke „erfunden“; echte Worte nur aus gemeinfreien Quellen (Thronrede 4. 8. 1914, Scheidemann 12. 5. 1919, Vertragstext). Umfang: 12 Seiten (9 Kompetenzen + 3 Recaps), Deutsch und Englisch vollständig. Aus: Kriegsverlauf nach 1917 im Detail, Novemberrevolution (#520), Imperialismus (#518).
Lernweg je Kompetenz: Die Lernenden legen die Bündnisketten selbst auf der Karte fest (Karte 1914, Auswahlübung), urteilen in der Julikrise, wo man hätte anhalten können (Reihenfolge und Begründung), lesen Briefe als Quellen und vergleichen Perspektiven, lesen ein Denkmal als Spur, vergleichen zwei Kartenstände (1914/1919) und zwei Sichten auf den Vertrag. Fehlvorstellungen: Attentat = Ursache (Anlass/Ursache), „Deutschland allein schuld“ ohne Bündnisse, Versailler Vertrag = Ende des Krieges 1918, 1917 = Kriegsende.


<!-- Strand or subject, competencies by chapter (ids), didactic approach, scope, sources and licences, open questions. -->

## Explore

<!--
- Find out what the app teaches, for whom, how much and how it looks. Ask; write no code, run no `create`.
- An answer counts only in the creator's words under "Answers". At most 2 questions per message, one topic each.
-->

### Tasks

- [x] Check the start: the folder `.agents/skills/lernapps-app` exists (else stop and tell the creator that the folder
      was not started with `init`), and `git branch --show-current` prints `work` (else `git switch -c work`).
- [x] Load skill `lernapps-app`. Tell the creator in two sentences what a lernapps app is and where it will live,
      and that you do the technical part (GitHub) at the end.
- [x] Interview: ask the topics "Goal" and "Learners" of "Answers".
- [x] Load skill `lernapps-map-assignment` and do what it says: the map's competencies under "Notes", or its
      assignment. A subject without a map: skip this task and say so.
- [x] Load skill `lernapps-exercise-patterns` and read its reference for the subject. Note under "Notes" how learners
      will practise what the goal names.
- [x] Choose the archetype as skill `lernapps-app` says. Write it and its reason under "Key decisions".
- [x] Run `npx --no -- lernapps skills --archetype <name>` with the chosen archetype. It installs the archetype's
      skills and adds the archetype's tasks to this plan.
- [x] Load skill `lernapps-explainer-design`. An explainer has the look of the runtime: write "fixed by the
      archetype" under the topic "Look and feel" of "Answers".
- [x] Interview: ask every other topic of "Answers", in order. Leave out only a topic that an answer of the creator
      already covers, and note which answer. A topic nobody answered is asked once before you write an assumption
      with "(guess)".
- [x] Load skill `lernapps-content-research` and research as it says. Write under "Notes": the strand or subject, the
      competencies by chapter with their ids, the sources you opened.
- [x] Write under "Notes" which competency goes on which page and which pages form a chapter, as "Map the content" of
      skill `lernapps-explainer-design` says. Per page, name the prerequisites the app does not practise.
- [x] Write under "Notes", one line per competency: how learners get there (they derive it, they do not only read it
      off), and which misconception the feedback catches.
- [x] Write under "Notes" the scope: what is in, what is out and why, the data range (for example "all main-group
      elements", never a silent "1–20"), the languages.
- [x] **Checkpoint:** research. Show in plain words: the strand or why none, the competencies by chapter, the didactic
      approach, the scope, every "(guess)", the sources and what is unchecked, the archetype and its reason. Stop and
      wait. Changes: change them, then ask again.
      Creator: Auftrag des Orchestrators: autonom bis zum PR, de+en, Umfang wie Issue #519

### Answers

<!-- The interview: per topic the creator's answer, in their words. Keep the topics. -->

- Goal: what learners do in the app, what they learn.
- Learners: subject, school year, prior knowledge.
- Model and focus: an app of the catalog (https://lernapps.net/apps/llms.txt) as model; what matters most (exercises,
  visualisations, game feel).
- Hurdles: misconceptions and mistakes of the learners; the creator's examples and experiments.
- Content: who writes it (creator, you, from sources); own material (worksheets, tests).
- Amount: how much content in the first version; what comes later.
- Languages: German only, or German and English. Never English only.
- Look and feel: calm like a worksheet, or like a game (colours, praise, effects); dark mode.
- Terms: the creator's words for the main things in the app, used everywhere.
- Finding the app: what teachers and parents would search for.

## Plan

<!--
- Map the confirmed content onto the archetype. No new content questions: a gap in the content goes back to Explore.
- The creator confirms the plan in one read.
-->

### Tasks

- [x] Map the content as "Map the content" of skill `lernapps-explainer-design` says, and write the result under
      "Content method".
- [x] Choose a pattern per competency as skill `lernapps-exercise-patterns` says, and add it to "Content method".
- [x] Add to "Content method" one line per page, as "Engagement" of skill `lernapps-explainer-design` says: the
      opening task, the change of activity, the reward, the story.
- [x] Add the tasks of Code, each one a piece of work that ends in a commit. First the pattern: one complete page or
      screen, `npx --no -- lernapps plan add --at pattern "<task>"`. Then the others, one call each:
      `npx --no -- lernapps plan add --at pages "<task>"`. Each task says what it builds and what it shows.
- [x] Draw a sketch of each screen, component or interactive exercise: a static SVG or image, or the steps with what
      learners see after each. Keep the files in `.vibe/sketches/`.
- [x] Show the creator, short: goal, competencies by chapter, the Code tasks, the sketches, and the content method in
      plain words (what learners see and do, what the app cannot do). At most 2 questions.
- [x] **Checkpoint:** confirm the plan and the content method. Stop and wait for an explicit yes. Changes: change
      them, then ask again.
      Creator: Auftrag des Orchestrators: Plan wie gemeldet, bauen

### Content method

Aufbau jeder Seite: Zeitstrahl (G-01, nur erste Seite eines Kapitels, sonst Verweis), Einstieg mit Leitfrage, Material (Quelle als `quote` + Quellenkärtchen als `table`; Darstellung als `text` „Darstellung (Jahr)“), Übungen, Urteil am Kapitelende.
- Karte (G-02, Grundkarte Europa, zwei Stände 1914/1919): Das Kind schaltet um und sieht Bündnisse als Ketten (Gebiete der Blöcke mit Farbe und Muster) und die Neuordnung. Zur Übung dient eine `figure`/`labelled-figure` mit Buchstaben im Material; die Komponente prüft nichts.
- Feldpost: erfundene Briefe von Karl (Soldat, Westfront) und Anna (Schwester, Heimat) und Louis (Frankreich), je als `quote` mit Marke „erfunden, nach Feldpostbriefen“. Gewalt sachlich, ohne drastische Bilder.
- Muster: single-choice (Anlass/Ursache), ordering ohne Zahlen (Julikrise, Zeitfolge), matching (Bündnis → Land; Bestimmung → Folge; Sicht → Aussage), multiple-choice (Belege, Kartenvergleich), true-false (Denkmal).
- Bilder: eigene SVG-Zeichnungen (Graben-Schnitt, Kriegerdenkmal, Bündnis-Schema), als Zeichnung benannt; Text als `labelled-figure`.
- Engagement je Seite: Einstieg mit Frage/Brief, dann Karte oder Quelle, dann Übung; Belohnung: Urteil am Kapitelende („Wo hätte man anhalten können?“, „Was bleibt?“, „War der Frieden gerecht?“).
- Wiederholungen: ch1 imperialismus; ch2 industrialisierung-deutschland, spuren-der-vergangenheit; ch3 sozialismus-und-kommunismus, was-ist-eine-revolution. Kurz, ohne Übung.
- Ein späterer Agent ergänzt Kapitel 4+ (Stufe 9-10) als Inkrement im Branch work nach `.agents/skills/app-content/SKILL.md`.


<!-- One line each: the patterns and where; the figures and how they are made; the data files; each component, what it
checks and what it cannot; how a later agent adds a chapter. It becomes the content guide in Code. -->
<!-- An explainer: per figure, model and component its learning action in two to four sentences
(`explainer-representation-explained`); per page its prerequisites the app does not practise, and which get a recap
page, which a link. -->

## Code

<!--
- Build the app, locally on `work`, on your own. After each task: `plan done`, then one commit with the work and this
  plan. The hooks check each commit; a failing check is fixed from its message, as skill `lernapps-cli` says.
-->

### Tasks

- [ ] Load skill `lernapps-cli`. Create the app as its section "Create" says:
      `npx --no -- lernapps create --archetype explainer`.
- [ ] Fill the content guide `.agents/skills/app-content/SKILL.md` from "Notes" and "Content method": every heading,
      no "FILL IN" left. Commit it before any content.
- [ ] Load skill `lernapps-explainer`.
- [ ] Load skill `lernapps-content-questions`. Read whole, with your file tool, each reference that "Read when" of
      skill `lernapps-explainer` names for this app's content.
- [ ] Decide whether the app needs `scope`, as "`scope`" in
      `.agents/skills/lernapps-explainer/references/structure.md` says. Write the choice under "Key decisions".
- [ ] Musterseite Kapitel 1: Gerüst, Komponenten G-01/G-02 kopieren, Seite Bündnisse und Wettrüsten mit Karte 1914
<!-- tasks: pattern (1 added): the one page or screen that is the pattern for the others -->
- [ ] Load skill `lernapps-learner-check` and do its learner check on the pattern page. Fix what it finds.
- [ ] Do the subject check of skill `lernapps-learner-check` on the pattern page. Fix what it finds.
- [ ] **Checkpoint:** the pattern page. Show the creator the page and ask whether the others may follow it. Stop
      and wait. A change: change the pattern first.
- [ ] Seite Julikrise 1914 und Recap Kapitel 1
- [ ] Kapitel 2: Recap, Stellungskrieg, Heimatfront, Erinnerung mit Feldpostbriefen und Zeichnungen
- [ ] Kapitel 3: Recap, Russische Revolution, Epochenjahr 1917, Versailler Vertrag, Neuordnung mit Karte 1919
- [ ] Glossar, Englisch vollständig, Selbsteinschätzung, Gegenwartsbezug
<!-- tasks: pages (4 added): the other pages or screens, after the pattern -->
- [ ] Update the content guide so that it describes the app as built (`app-content-matches`).
- [ ] Run `npx --no -- lernapps check` until it passes.
- [ ] Look at every screen and state, at 360 px and on a desktop, as "Look at the app" of skill `lernapps-cli` says.
      Compare each with its sketch.
- [ ] Do the whole-app check of skill `lernapps-learner-check`. Fix what it finds; write under "Notes" what.
- [ ] Do the subject check of skill `lernapps-learner-check` on all pages. Fix what it finds; write under "Notes" what.

## Commit

<!--
- Put the app on GitHub, publish it with the creator's yes, then list it. A push to `main` publishes.
- Open the pull requests (to `main`, to the catalog) without asking: they publish nothing.
- The creator asked to stop before publishing (a trial): stop here and say so.
-->

### Tasks

- [ ] Load skill `lernapps-explainer-self-assessment`. Add the self-assessment as it says, or write under "Key
      decisions" why the app has none. Commit.
- [ ] Load skill `lernapps-github`. Set up the repository and Pages as it says.
- [ ] Push `work`, open the preview pull request and see its checks to green, as skill `lernapps-github` says.
- [ ] **Checkpoint:** publish. Show what the app does and the preview link from the comment "Vorschau der App". Ask
      whether it may go online. Stop and wait for the yes.
- [ ] Load skill `lernapps-commit`. Publish as skill `lernapps-github` says, and confirm at the address it names that
      the app shows.
- [ ] Load skill `lernapps-listing`. Write the entry under "Entry draft" as it says, with the creator's answer to
      "Finding the app".
- [ ] Fill the retrospective.
- [ ] Commit this plan on `main` and push it: the listing check and the review read it there.
- [ ] **Checkpoint:** list. Open the listing pull request as skill `lernapps-listing` says, without asking first: the
      pull request is the review. See it to "bestanden", then show the creator the pull request and its result.
- [ ] If the plan changed since its last push, commit it on `main` and push again.

### Entry draft

<!-- YAML valid against the entry schema the listing skill names. Only known values, never invented. -->

```yaml
```

## Retrospective

<!-- At the end of Commit, before the listing pull request. Facts, short, no names. Read by review and evals. -->

### Phases reached

<!-- Last phase completed, checkpoints passed. E.g. "commit; confirmed, published". -->

### Creator turns after the plan

<!-- Number of creator messages after the confirmation, topic of each. Target: at most 3. -->

### Where I had to guess

<!-- Each gap in plan, skills, messages or answers, and your choice. "None" if none. -->
