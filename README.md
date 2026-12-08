# HopeScroll

A swipe-through study app for a Calc III final (Stewart, *Calculus: Early Transcendentals* 9e: Ch 12, 13.1–13.3, 14, 15, 16).

- Full-screen cards, one per idea: concepts, formula sheets, step-by-step examples.
- 47 kinds of multiple-choice practice questions with **random numbers every time**, sized to do in your head.
- Missed questions go to a "Review again" pile. Bookmarks and score are saved on your phone.
- Installs as an app and works offline.

## Install on Android

1. Open the GitHub Pages link in **Chrome**.
2. Tap **Install** in the app's top bar (or Chrome's ⋮ menu → **Install app**).
3. Open HopeScroll from your home screen. After the first visit it works without internet.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app: cards, question generators, styles |
| `manifest.webmanifest` | App name, icon and colors for installing |
| `sw.js` | Service worker that saves the app for offline use |
| `icons/` | App icons |

## Updating

Edit `index.html`, then bump `VERSION` in `sw.js` (for example `hopescroll-v2`) so installed copies fetch the new version.
