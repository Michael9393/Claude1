# Spec: Gevaarherkenning (hazard perception) with still SVG scenes

- **Status:** draft (11 December 2026)
- **Priority:** Must
- **Related:** backlog #7. Touches the [exam-ready-loop](exam-ready-loop.md) (AC-6 and AC-32 honesty notes, plan, readiness, mock exam). Later overlap with #21 (hotspot / drag questions) and #22 (untimed mode).

> **Split (keeps slice 1 small enough to ship in days).** Approve the whole spec, build in this order:
> **Slice 1:** 20 timed still scenes in their own menu, with full links to history, mistakes, Vandaag and readiness (AC-1 … AC-21).
> **Slice 2:** 40+ scenes and scenes inside the mock exam (AC-22 … AC-25). Starts only after the CBR answer-set check (open question 1).
> **Slice 3 (outline only, own spec later):** simple SVG animation and "tik het gevaar aan" (hotspot).

## Summary

The user has not taken the exam yet. The November 2026 target has passed and no new date is known. Hazard perception is the biggest gap the reviews found: "not present at all" (R2 instructor), and market bet 1 (R2 market). Since 7 April 2025 the CBR exam has no separate hazard section any more (it used to be 25 photos, about 8 s each, answered with "remmen / gas loslaten / niets"). Instead, short **animations** that test "waarnemen en voorspellen" sit among the 50 questions, using question types like meerkeuze, hotspot and slepen (`docs/verificatie.md`, "Examenvorm", based on secondary sources and search summaries because cbr.nl was blocked).

**We have not verified** whether the animation questions still use the answer set "remmen / gas loslaten / niets". This feature therefore trains the **underlying skill**: spot the cue, predict what happens next, and pick the right reaction under time pressure. It does not claim to copy the exam format. Still top-down scenes are the cheap way in. They reuse the look and the colour tokens of `js/intersection.js`.

## User stories

- As a first-time candidate, I want to practise spotting hazards under time pressure, so that the animation questions in the real exam don't surprise me.
- As a candidate, I want to see after each scene what I should have noticed and why, so that I learn the cue and not the picture.
- As a candidate, I want wrong scenes to come back via my mistakes and the daily plan, so that hazard perception gets the same follow-up as the rest.
- As a candidate, I want the readiness check to tell me honestly how far this practice reaches, so that I don't book on false confidence.

## Content rules (what makes an answer defensible)

Hazard judgements are less clear-cut than legal rules, so every scene must follow these rules:

1. **Three reactions, defined once** (shown on `#/gevaar`; the wording must be checked against CBR material, open question 1):
   - **Remmen:** there is danger now, or it starts right away. Without braking you hit someone or force them to brake or swerve. This includes having to stop, for example for a pedestrian on a zebra crossing.
   - **Gas loslaten:** danger *can* arise, or the situation calls for less speed, but braking is not needed yet. You slow down and stay ready to brake.
   - **Niets:** your current speed fits the situation.
2. **Fixed assumptions**, stated on the intro screen: you drive at the speed shown, with your foot on the gas; that speed is allowed; the road is dry and it is daytime, unless the drawing shows otherwise. An arrow means the object is moving; no arrow means it is standing still.
3. **One deciding cue** per scene. It is named in `cue` and visible in the drawing itself, not only in the text.
   - **Not the odd one out.** Every scene has at least one other object (besides "jij") that is *not* a hazard, so the hazard cannot be found by looking for the only extra object.
   - **Distance is readable.** Each layout has a fixed scale (the designer sets it, e.g. 300 units ≈ 60 m) and the drawing shows a small scale bar ("10 m"). The choice between remmen and gas loslaten must follow from the cue plus that distance.
   - **No borderline scenes.** A scene whose answer depends on a few metres or a few km/h (near the remmen/gas boundary) is not used.
   - **What the driver can't see is shaded.** Areas hidden from "jij" (behind parked cars, a bus, a hedge) are shaded, so a top-down view does not show more than a driver could know. A cue in a shaded area is only the part that sticks out (a ball, feet under a bus).
4. **Legal or teaching basis** in `source`:
   - RVV 1990 art. 19: you must be able to stop within the distance you can see and that is free.
   - WVW 1994 art. 5: you must not cause danger or hindrance. Note: the brief calls this "RVV art. 5", but the rule is in the Wegenverkeerswet; check it in the CC0 copy.
   - The relevant RVV article where a rule applies (art. 15, 18, 49, 50, 54, …), or "CBR-leerstof: gevaarherkenning" for the reaction choice itself.
5. **`explain` says why the other two answers are wrong.**
6. **Blind check on the picture.** Two separate reviewer passes (subagents) answer every scene without seeing the answer. They get only a screenshot of the rendered scene at 360 px wide plus the context line, not the data, `alt`, `cue` or `title`, so the check proves the cue is visible in the drawing. A scene only ships if both pick the authored answer. If they disagree, the scene is redrawn or dropped, and that is noted in a new "Gevaarherkenning" section of `docs/verificatie.md`.
7. **No shortcuts.** Answers are spread over the bank (AC-2). Use contrasting pairs with the same layout and a different cue: a child standing still on the pavement means gas loslaten; a child stepping onto the road means remmen.

## Acceptance criteria

**Slice 1: content**

- **AC-1:** Given `js/data/gevaar.js`, then `node tests/validate.js` fails unless every scene meets all of these:
  - a unique `id` starting with `g-` that no other item uses;
  - `answer` is one of `remmen`, `gas`, `niets`;
  - non-empty `title`, `cue`, `explain`, `alt` and `source`;
  - `speed` is an integer from 5 to 130;
  - exactly one object has `you: true`;
  - at least one object has neither `you` nor `hazard` (content rule 3);
  - every object `type` is one the renderer knows;
  - the `id` appears in `docs/verificatie.md`.
- **AC-2:** Given slice 1, then the bank holds at least 20 scenes and each answer is correct in at least 5 of them. `validate.js` fails if either is not met.

**Slice 1: one scene**

- **AC-3:** Given `#/gevaar`, then the page shows:
  - the three definitions and the assumptions (content rules 1–2);
  - "x van 20 situaties geoefend";
  - the note "Het echte examen gebruikt korte filmpjes. Of daar dezelfde drie antwoorden bij horen, is nog niet nagekeken." (it changes once open question 1 is answered);
  - a button "Start (10 situaties)";
  - a "Voorbeeld" scene that runs exactly like a real one (timer, feedback) but records nothing, so the first real scene is not lost to finding "jij" and the direction of travel.

  The session takes never-seen scenes first, then the ones seen longest ago (`U.freshFirst`). "Nog een ronde" gives the next 10. If there are fewer than 10 scenes, it uses all of them.
- **AC-4:** Given a scene, then the screen shows:
  - the drawing;
  - the context line, e.g. "Jij rijdt 30 km/h · woonwijk";
  - the prompt "Wat doe je? Je hebt 8 seconden.";
  - a countdown in whole seconds plus a shrinking bar;
  - three buttons, always in this order: "Remmen", "Gas loslaten", "Niets".

  The `title` stays hidden until the scene is answered (as with voorrang).

  Every scene starts with a short ready screen: the context line and a button "Start situatie". The drawing and the timer appear only after that tap, so the user always knows the speed and place before the clock runs, also when a scene shows up in Vandaag between untimed questions.
- **AC-5:** The time limit is 8 s, measured with a monotonic clock (`performance.now()`) from the first frame in which the drawing is painted (`requestAnimationFrame` after insertion), not from DOM insertion, so a slow phone loses no time. The countdown shows the remaining whole seconds rounded up: "8" at the start, "1" from 7.0 s up to 7.999 s. A tap at 7.9 s counts. With no answer at 8.0 s, the buttons are disabled and the answer is wrong, with given = "Te laat". A pure `U.hazardResult(answer, choice, elapsedMs, limitMs)` returns `{ ok, given }` and is tested in `tests/logic.js`:
  - `('remmen','remmen',7999,8000)` returns `ok: true`;
  - `('remmen','remmen',8000,8000)` returns `ok: false, given: 'Te laat'`;
  - `('gas','niets',3000,8000)` returns `ok: false, given: 'Niets'`.
- **AC-6:** Only the first tap counts; later taps do nothing. Changing the device clock does not affect the timer.
- **AC-7:** Given the page becomes hidden before an answer (switching apps, locking the screen), then the attempt is void and nothing is recorded. When the page is visible again, the drawing is covered by "Gepauzeerd" and the scene moves to the end of the session (so the user doesn't get the same scene back right away with a fresh 8 s after already seeing it). If it was the last scene left, it is skipped for this session and the summary says "1 situatie overgeslagen".
- **AC-8:** After an answer or time-out, the feedback shows:
  - the result in words ("Goed!", "Helaas, fout." or "Te laat.");
  - "Juist antwoord: Remmen" (or whichever applies);
  - the `cue`, the `explain` text and the source;
  - the title.

  The scene is redrawn with each `hazard` object circled in a dashed ring and labelled with a number and name (e.g. "1: bal"), so colour is not the only signal. "Volgende" gets focus.

**Slice 1: links to what exists**

- **AC-9:** Each answer goes through `store.recordAnswer(item, ok, given)`, with topic `gevaar` (display name "Gevaarherkenning"). That means `history`, `seen`, `mistakes` and "gedaan" (`practisedDay`) all follow the existing rules, including first answer per day (exam-ready-loop AC-2). `given` is "Remmen", "Gas loslaten", "Niets" or "Te laat". A void attempt (AC-7) records nothing.
- **AC-10:** Scenes never get a flashcard (`srs`) entry, also not when answered in Vandaag, and they are in no flashcard deck. This is the same treatment as voorrang.
- **AC-11:** Given a wrong scene, then Foutenlogboek lists it as "Gevaar: <place>, <speed> km/h" (e.g. "Gevaar: woonwijk, 30 km/h") under "Gevaarherkenning", never by `title` or `cue`, so the list doesn't give the answer away before practising. Practising it there shows the scene timed. A mistake resolves after correct answers on two different days (existing rule).
- **AC-12 (depends on open question 5):** Given unseen scenes, then they count in *U* and can appear in Vandaag as new items, open scene mistakes appear as mistakes, and they are always timed.
- **AC-13 (depends on open question 4):** Given the readiness block, then eis 2 lists "Gevaarherkenning" like any other topic (e.g. "nog geen antwoorden"). "Oefen Gevaarherkenning" starts up to 15 scenes (`U.topicPractice`).
- **AC-14:** Given slice 1, then the mock exam contains no scenes. Scenes have `part: 'gevaar'`, so the kennis and inzicht pools in `runExam` never select them. Eis 1 is unchanged.
- **AC-15:** The honesty texts change to the following:
  - Readiness (exam-ready-loop AC-32): "Gevaarherkenning oefen je hier alleen met stilstaande tekeningen. De filmpjes uit het echte examen en de vragen met foto's meet deze app niet. Oefen die met je theorieboek of een cursus met filmpjes." The note must not suggest that the topic is covered.
  - Mock-exam page and result (exam-ready-loop AC-6): "In het echte examen zitten ook filmpjes over gevaarherkenning en vragen met foto's. Die zitten niet in dit proefexamen, dus een voldoende hier is geen garantie."
  - The note at the bottom of the start page no longer says that gevaarherkenning "zit er nog niet in".
  - "Bekende beperkingen" in `verificatie.md` is updated to match.
- **AC-16:** The start page has a tile "Gevaarherkenning" ("20 situaties", "x geoefend") linking to `#/gevaar`. The designer decides whether it also goes in the nav.

**Slice 1: phone, accessibility, offline, data**

- **AC-17:** At 320×568 and 360×640 viewports, while a scene is open:
  - the drawing, the timer and all three buttons are visible without scrolling;
  - there is no horizontal scroll;
  - each button is at least 44×44 px.

  On the feedback screen, focus moves to the result line and the page is scrolled to the top, so the result is seen first on a small screen; the rest may scroll.
- **AC-18:** The scene SVG has `role="img"` and an `aria-label` taken from `alt`. That text describes the situation without naming the answer. The timer has `role="timer"` and is not announced every second. The time-out is announced through the existing live feedback region. "Jij" is marked with a text label, and objects differ by shape and label, not by colour alone.
- **AC-19:** The scene uses the `css/style.css` tokens (`--road`, `--grass`, …). Text in the scene has at least 4.5:1 contrast in light and in dark mode. With `prefers-reduced-motion`, the bar does not animate; the seconds count still shows.
- **AC-20:** The new files are in the `sw.js` asset list and `CACHE` is bumped. After one online visit, `#/gevaar` works offline.
- **AC-21:** Given old or broken saved data, or a history entry or mistake for a scene id that is no longer in the bank, then every screen renders without errors. Unknown ids are ignored, as today (`known()`).

**Slice 2: more scenes and the mock exam**

- **AC-22:** The bank holds at least 40 scenes, each answer correct in at least 10, covering at least 4 places (woonwijk, binnen de bebouwde kom, buiten de bebouwde kom, autosnelweg).
- **AC-23:** Given a new mock exam, then it holds *N* scenes (open question 6) in place of *N* inzicht questions, so the total stays 50. They are picked fresh-first (exam-ready-loop AC-33).
- **AC-24:** In the mock exam, each scene keeps its own 8 s limit inside the 30-minute clock and gives no feedback. A time-out counts as wrong. The result screen shows a "Gevaarherkenning" topic row.
- **AC-25:** The mock-exam honesty texts are updated to say that the mock now contains still scenes, not animations.

## Edge cases

- **First use:** no scenes seen, so the page shows "0 van 20 situaties geoefend". Readiness shows "Gevaarherkenning: nog geen antwoorden" (if open question 4 is "yes").
- **Empty bank** (all scenes removed): no tile and no route content ("Nog geen situaties"); the topic disappears from readiness (exam-ready-loop AC-34).
- **Too long:** `title` at most 60 characters and `alt` at most 300 (checked by `validate.js`), so the screen stays readable at 320px. History stays capped at 20 per topic.
- **Memorising:** with 20 scenes, the user will have seen every scene within a few sessions, and later answers partly measure memory. Contrasting pairs (content rule 7) limit this; how readiness deals with it is open question 4.
- **Duplicate:** the same scene twice on one day counts once in history (existing AC-2). Two tabs: existing `storage` sync.
- **Time-out and leaving:** a time-out counts as a wrong answer. Hiding the page voids the attempt and moves the scene to the end (AC-7). Leaving the route mid-scene records nothing, and no leave guard is needed.
- **Offline:** everything is local (AC-20).
- **Old or broken data:** nothing new is stored, so there is no migration and `VERSION` stays 3.
- **Errors:** if a scene has an unknown object `type`, the renderer skips that object and `validate.js` fails on it. If storage is full, the existing silent `save()` applies.

## UI notes

The screens are:

- `#/gevaar`: intro with the definitions, the assumptions, progress and Start.
- The timed scene: drawing, context line, timer, three buttons.
- Feedback: hazards marked, cue, explanation, source.
- The existing session summary.

The view is top-down, viewBox 300×300 like `kruispunt`. Layouts in slice 1:

- `weg`: a straight road with two lanes and pavements.
- `kruispunt`: reuses the arms of `intersection.js`.

The designer picks the shapes for the object types and the layout. On a phone, the 8-second window means the buttons sit right under the drawing.

## Data

Nothing new goes into `localStorage`. Answers use the existing `history`, `seen`, `mistakes`, `answeredDay` and `practisedDay`, so `clean()` needs no change. The content shape is:

```js
// js/data/gevaar.js (content, loaded before store.js; not stored)
RB.gevaar = [{
  id: 'g-bal-woonwijk',
  title: 'Bal tussen geparkeerde auto\'s',          // hidden until answered, max 60
  layout: 'weg',                                   // 'weg' | 'kruispunt'
  place: 'woonwijk',                               // 'woonwijk' | 'binnen de bebouwde kom' | 'buiten de bebouwde kom' | 'autosnelweg'
  speed: 30,                                       // jouw snelheid in km/h, 5–130
  objects: [                                       // x, y in viewBox 0–300; dir N/E/S/W; moving: draw an arrow
    { type: 'auto', x: 130, y: 250, dir: 'N', moving: true, you: true },
    { type: 'auto', x: 205, y: 150, dir: 'N' },    // geparkeerd
    { type: 'bal', x: 182, y: 125, moving: true, hazard: 'bal' }  // hazard: label shown after answering
  ],                                               // slice-1 types: auto, vrachtauto, bus, tram, fiets, voetganger, kind, bal, zebrapad, haaientanden, bushalte
  answer: 'remmen',                                // 'remmen' | 'gas' | 'niets'
  cue: 'Er rolt een bal tussen de geparkeerde auto\'s de weg op.',
  explain: 'Waar een bal is, kan een kind achteraan komen. ... Gas loslaten is te weinig: ... Niets: ...',
  alt: 'Woonstraat, rechts geparkeerde auto\'s. Tussen twee auto\'s rolt een bal de weg op. Jij rijdt 30 km/h.',  // max 300
  source: 'RVV 1990 art. 19; CBR-leerstof: gevaarherkenning'
}];
// Registered in app.js as { id, kind: 'gevaar', part: 'gevaar', topic: 'gevaar', scene }; RB.topics.gevaar = 'Gevaarherkenning'.
```

If open question 3 adds an untimed toggle, it would be `prefs: { gevaarZonderTijd: false }`. `clean()` would keep it only if it is a boolean (otherwise `false`), and the field is added without a version bump.

## Scope

- **In (slice 1):**
  - `js/data/gevaar.js` with 20 or more scenes;
  - a scene renderer (`weg` and `kruispunt` layouts) that reuses shapes and tokens from `intersection.js`;
  - the `#/gevaar` route and start tile;
  - the 8 s timer with void-on-hide;
  - feedback with marked hazards;
  - recording through `recordAnswer`;
  - Foutenlogboek, Vandaag and readiness links;
  - flashcard exclusion;
  - honesty texts;
  - `validate.js` and `logic.js` checks;
  - the `verificatie.md` section;
  - smoke test of the route;
  - `sw.js`.
- **In (slice 2):** 40 or more scenes, and scenes in the mock exam.
- **Out:**
  - Animation and hotspot (slice 3, own spec). Still scenes come first because the answer format of the real animations is unverified, so building animation timelines now could be wasted. Each animated scene also costs several times the authoring and review effort of a still one, and the deciding skill (seeing the cue, predicting) can be trained with stills.
  - A driver's-eye perspective (open question 2).
  - Photos and video.
  - Sound.
  - Per-scene statistics beyond the topic.
  - An untimed mode, unless open question 3 adds it.
  - Changes to plan formulas or readiness thresholds.

## Open questions

- [ ] **1. Answer set not verified.** Do we build slice 1 with "remmen / gas loslaten / niets" now?
  - (a) Yes, build now, check cbr.nl via search results in parallel, and adjust the texts afterwards. The skill (cue → reaction) is the same either way.
  - (b) First check (a few hours), then build. The user advocate recommends this: if the animation questions now ask "tik het gevaar aan" or "wat gebeurt er hierna", a three-button drill trains the wrong reflex, and slice 1 would ship with a "nog niet nagekeken" note.

  *PM recommendation: (b). The check is short compared with writing and blind-checking 20 scenes.*

  Whichever you pick, the check outcome goes into `verificatie.md`, and slice 2 waits for it.
- [ ] **2. View.**
  - (a) Top-down, from above, the same style as the voorrang crossings. *Recommended: cheap, reuses the drawing code.* Downside: you see more than a driver would.
  - (b) A driver's-eye view. Closer to the exam, but about twice the drawing work and a new renderer.
- [ ] **3. Time per scene.**
  - (a) 8 s, like the old CBR photo section. *Recommended.*
  - (b) 5 s.
  - (c) 10 s.

  Also: do you want a "zonder tijd" switch for learning?
  - Yes.
  - No. *Recommended for slice 1.*
- [ ] **4. Readiness.** How does gevaarherkenning count?
  - (a) As a normal topic in eis 2 (20 answers, 90%). Risk (user advocate): with 20 scenes you will have seen them all within a few sessions, so 90% may measure memory, not skill, and could turn "Klaar" on too early.
  - (b) As a separate fourth eis.
  - (c) Not counted; the honest note only, until there are 40+ scenes. *Recommended by the user advocate and the PM.*
  - (d) Counted, but only the first answer per scene ever.
- [ ] **5. Vandaag.** Do scenes go into the daily plan as new items and mistakes?
  - (a) Yes. *Recommended.*
  - (b) No, only through the Gevaarherkenning menu.
- [ ] **6. Mock exam (slice 2).** How many scenes per 50-question mock? The real number is unknown.
  - (a) 3.
  - (b) 5. *Recommended once there are 40 or more scenes.*
  - (c) 8.
  - (d) None; keep scenes out of the mock. The user advocate leans here: still scenes inside the mock change what eis 1 means and make new mock scores incomparable with earlier ones.

  *PM recommendation: approve slice 1 only now, and decide slice 2 after question 1 is answered and you have used slice 1 for a while.*
- [ ] **7. Size of slice 1.**
  - (a) Ship at 20 scenes. *Recommended.*
  - (b) Ship sooner at 12, then grow.
- [ ] **8. Slice 3 (animation / hotspot).** Keep it on the backlog, or drop it?
- [ ] **9. Your theory book.** Does it come with online videos or animations for gevaarherkenning (a code or a website)? If yes, the honesty texts point to that instead of "theorieboek of een cursus", since still scenes can't replace practising with moving images.
