# LEXORA — Vocabulary 4000
**Learn. Remember. Express. Master.**

Content edition 0.1 — partial deliverable, not a completed 4,000-entry product. This project contains an authored first week (80 entries) and a 365-day planned calendar. Days 8–365 are marked pending. It does not meet the requested full-year content requirement. No public URL has been deployed. No backend, account, API key, AI service, paid service, or advertisement is required by the code.

## Try locally
Extract the ZIP. Open a terminal in the folder containing `index.html` and run `python -m http.server 8000` (Windows: `py -m http.server 8000` if necessary). Visit `http://localhost:8000/` in a regular browser. Opening index.html by double click is not supported: the data and JS modules need HTTP(S). For normal use without Python, publish to GitHub Pages as explained in DEPLOY.md.

## Use
1. Open Initial diagnostic. The optional preset applies the supplied four passive and seven unknown words; users may ignore it. The preset is not a full placement test.
2. Open Today's lesson and follow the four timer phases. Mark words introduced only after studying; a first review is scheduled for the next day. Mark status independently of introduction and mastery. Mastered words can be skipped.
3. Use Spaced repetition, select Due reviews, click Start. Attempt before revealing. Again/Hard/Good/Easy update actual next review dates. Unreviewed due items remain available. The review limit restricts a session, not total pending items.
4. Open a word and write notes; auto-save uses IndexedDB. Use Flashcards/Active recall for typed or choice exercises. English-to-Bengali uses choice grading; only listed variants are accepted for typed recall. Open-ended production is self-rated or can be copied into an optional external tutor.
5. Use Daily tests, Weekly assessments, and available-content cumulative practice; full monthly, quarterly and final assessments cannot be populated without the remaining vocabulary. Scores and mistakes stay local.
6. Use Speaking practice for a copyable conversation prompt and self-assessment. Record successful real-life uses manually.
7. Export a JSON backup regularly from Settings. CSV exports and printing are provided. Data does not sync across devices or domains. Never publish your backup or private notes. Clearing browser/site data may delete progress.

## Project layout
- `index.html`, `styles.css`, `app.js`: responsive UI and controllers
- `data/vocabulary.json`: 80 original entries with stable IDs
- `js/storage.js`: IndexedDB schema 1, version check and state persistence
- `js/srs.js`: adaptive interval engine
- `js/assessment.js`: question generators and scoring
- `js/notebook.js`: notebook fields and CSV export
- `manifest.webmanifest`, `sw.js`, `icons/`: install/offline assets
- `tests/unit.mjs`: reproducible checks (`node tests/unit.mjs` with Node 22+)
- `DEPLOY.md`, `SOURCES.md`, `QUALITY-AUDIT.md`, `TEST-REPORT.md`: documentation

## Privacy and updating
The app stores data in IndexedDB, separately per browser profile/origin, not per account; people sharing a browser profile share that profile's learning state. Only the public app source and vocabulary are published. No analytics or ads in the source. External dictionary and speaking links have their own privacy and access terms. Speech synthesis is device/browser dependent. Installability and offline use depend on browser support, secure origin and successful caching. Backups include private writing. Preserve IDs and schema when adding content. Update cache version in sw.js when replacing files; retain all asset paths. Full migration beyond schema 1 has not been implemented. See DEPLOY.md and audit for limitations.
