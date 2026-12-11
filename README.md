# HopeScroll

A swipe-through study app for a Calc III final (Stewart, *Calculus: Early Transcendentals* 9e: Ch 12, 13.1–13.3, 14, 15, 16).

- Every section opens with a **Start here** card that explains the idea from scratch, then one card per topic (concepts, formulas, chalk diagrams) and 71 step-by-step worked examples: 188 learn cards in all.
- A **Topics** menu groups every topic under its textbook section; tap one to jump to it in the feed and keep scrolling from there.
- 65 kinds of multiple-choice practice questions with **random numbers every time**, sized to do in your head.
- A **Past finals** filter: the problem types that came back across eight old finals (2010–2025), each rebuilt as a no-paper question, plus a card showing how often each type appeared.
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
