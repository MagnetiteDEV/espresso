# Espresso — Italian A1 PWA

Persian Italian-learning PWA based on **Nuovo Espresso** 1–6 (A1–C2): vocabulary for all six books (5,167 words with Persian meanings, type, plural/note and examples) plus grammar for all six books (263 topics for A2–C2 with Persian explanations, structure/conjugation, examples and tips).

- Two files: `index.html` + `sw.js` (offline cache, network-first). Open in Safari, or Add to Home Screen on iPhone.
- Level selector (A1–C2) across the path, word list, quiz and grammar tabs; Duolingo-style path with flashcard chunks per lesson, glass iOS buttons, grammar folders with Persian teaching and per-lesson grammar exercises (fixed questions plus article/plural drills from the lesson nouns). Lesson progress is 70% vocabulary + 30% best grammar-exercise score, tracked per book.
- Grammar tab has a level selector (A1–C2); A2–C2 topics can be marked as read, progress is tracked per book, and every lesson has a grammar exercise (one question per topic, 263 questions for A2–C2, with Persian explanations and best-score tracking).
- Female Italian TTS (rate 0.9), quiz, search, daily goal.
- Progress is saved on-device (localStorage, persistent-storage requested) with export/import backup.
- Path tiles: one colour per book (A1 green … C2 red), light to dark across lessons, glossy with sheen on the current tile.

Live: enable GitHub Pages (Settings → Pages → Deploy from branch → main, root) to serve it.
