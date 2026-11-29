# JLPT Study

A small web app for studying for the JLPT (Japanese-Language Proficiency Test). It currently covers N5: vocabulary, kanji, grammar and kana, with flashcards, quizzes and a review of missed items.

- Open it at https://yuyaokuyama-dev.github.io/JLPT/
- Works on phones. Use "Add to Home screen" to open it like an app; after the first visit it also works offline.
- Progress is saved in the browser on the device. There is no login and nothing is sent anywhere.

Everything is in `index.html` (no build step). `sw.js` provides offline support and `manifest.webmanifest` the home-screen icon.
