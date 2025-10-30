# Musical Chairs — Auto Control

A small single-page web app that automates play/pause for a "musical chairs" style game using either YouTube videos/playlists or local audio files.

## Features

- Play/pause automation with random play and break durations.
- Support for YouTube video/playlist or local audio files (multi-file queue).
- Language toggle: English and Bengali (Bangla).
- Theme toggle: Light / Dark.
- Simple UI with controls for min/max play and break durations.

## Files

- `index.html` — single-file app (HTML/CSS/JS). Open this file in a browser to run.

## How to use

1. Open `index.html` in your browser (double-click or serve with a static server).
2. Choose the Song source:
   - YouTube: paste a video or playlist URL and press `Start Game` (or `Test Play`).
   - File: select one or more local audio files.
3. Adjust `Min play`, `Max play`, `Min break`, `Max break` values and press `Start Game`.
4. Use `Pause` to pause/resume automation and `Stop & Reset` to stop and clear the player/queue.

Notes about autoplay: browser autoplay policies may require you to click Play manually the first time for videos or audio. The app shows localized messages when autoplay is blocked.

## Localization

- English is the default language on load. Use the language dropdown to switch to Bengali (বাংলা).
- The app centralizes UI strings in the `LOCALES` object inside `index.html`. Changing or adding translation keys there updates the UI.
- The language selection updates the document title and most UI text on-the-fly.

## Customization

- Button colors: you can edit the CSS variables or the `.btn-*` classes inside `index.html` to change colors.
- Theme: toggle between light and dark using the Theme dropdown. Colors are implemented with CSS custom properties.
- Persistence: the app currently does not persist language/theme choices across reloads. If you'd like, we can add localStorage to remember the last selection.

## Development / Testing

- No build step required. It's a static HTML page — open in a modern browser (Chrome, Edge, Firefox).
- If you prefer to serve it via a static server (helpful for some browsers' file URL restrictions), use a simple server, for example with Python 3:

```bash
# from inside f:/Self_Project/musical-chair-game
python -m http.server 8000
# then open http://localhost:8000 in your browser
```

## Where to change defaults

- Default language is set by the `<select id="langSelect">` default option and a small JS fallback in `index.html`.
- The localized strings are in the `LOCALES` object (look for `bn` and `en` keys) in `index.html`.
- The `applyLang()` function updates DOM text for each key; modify it if you add new UI elements.

## License & Credits

This is a small personal project. Feel free to adapt and reuse the code. No external dependencies other than the YouTube IFrame API (loaded dynamically when needed) and the Google font for Bengali rendering.

---

If you want, I can:
- Persist language/theme with localStorage (automatically apply on load).
- Convert remaining static Bangla text in the HTML to English to avoid language flash before JS runs.
- Add aria-labels and hover states for improved accessibility.

Tell me which you'd like next.