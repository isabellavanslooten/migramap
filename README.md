# MigraMap

A free, interactive web tool that walks users through a branching question tree to help narrow down the possible causes of their headache or migraine — so they can describe their symptoms more clearly before a doctor visit.

**Status:** Prototype — not yet medically reviewed or publicly launched

---

## What it does

MigraMap asks a short series of yes/no and multiple-choice questions, organized into six layers, and gives back:

- A short, ranked list of possible headache types
- A plain-language description of each
- A printable **"What to tell your doctor"** summary card
- Immediate emergency routing if red-flag symptoms are reported

It is **not a diagnosis**. It's a communication aid — a bridge between "I have a headache" and a productive conversation with a physician.

## The six layers

| # | Layer | What it asks about |
|---|-------|---------------------|
| 1 | Screening | Sudden "thunderclap" onset (routes to emergency care if present) |
| 2 | Primary vs. secondary | Fever + stiff neck, head trauma, focal neuro symptoms, new onset after 50, progressive worsening, positional pain |
| 3 | Pain | Location, quality, intensity, duration |
| 4 | Symptoms | Nausea, light/sound sensitivity, autonomic (eye/nose) symptoms, aura |
| 5 | Pattern | Frequency, cluster pattern, nocturnal waking, effect of activity |
| 6 | Triggers | Stress, dehydration, food, weather, sleep, medication-use frequency |


## Tech stack

- **Frontend:** HTML, CSS, and vanilla JavaScript — no framework, no build step
- **Routing:** simple hash-based router (`#/`, `#/age`, `#/question`, `#/emergency`, `#/results`, `#/disclaimer`, `#/resources`)
- **Hosting:** designed for GitHub Pages
- **Fonts:** Google Fonts (Fraunces, Work Sans, IBM Plex Mono) — loaded via CDN, so an internet connection is needed to render them
- **Data:** everything runs client-side. No personal health information is collected, transmitted, or stored.

## Project structure

```
index.html   # Entire app: markup, styles, and app logic in one file
README.md    # This file
```

Because it's a single static file with no dependencies, you can open `index.html` directly in a browser to test it locally — no server required.

## How the results are generated

Each answer can add weighted points toward one or more candidate headache types (migraine, migraine with aura, tension-type, cluster, medication-overuse, or possible secondary headache). At the end of the tree, the highest-scoring candidates are shown, ranked, with a relative match bar. This is a simplified heuristic loosely informed by ICHD-3 differentiating features — it is **not** a validated diagnostic algorithm, and the scoring logic in `buildQuestions()` and `TYPES` (inside the `<script>` block of `index.html`) is exactly what a physician reviewer should scrutinize before launch.


## Disclaimer

MigraMap does not provide medical diagnoses and is not a substitute for care from a licensed physician. If you are experiencing a sudden severe headache, a headache with fever and stiff neck, a headache after head trauma, or new weakness, numbness, confusion, or vision loss, seek emergency care immediately.
