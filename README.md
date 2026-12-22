# AICC — AI Command Center

The AI Command Center board, as a standalone app.

- **This repo** holds the app itself: one static page (`index.html`) served by GitHub
  Pages at <https://snaparstek.github.io/aicc/>, plus its icons and web manifest.
- **The data** lives in a private Google Sheet. Nothing from the Sheet is in this repo.
- **The back end** is a Google Apps Script web app (project "AI Command Center") that
  reads and writes the Sheet for the page. Every call must carry a private key.

## Why it is built this way

An Apps Script web app page is wrapped by Google in its own outer page. It cannot carry
an iPhone home-screen icon, and an iPhone will not show it full-screen as an app. A
static page on GitHub Pages can do both, so the page lives here and Apps Script is only
the back end, called with `fetch`.

## The private key

The key is made by the back end itself and kept in the Sheet's `Config` tab, next to a
ready-made private link (`…/aicc/#key=…`). Opening that link on a device, or pasting it
into the box the app shows, stores the key on that device. The key is never in this repo.
To change it, clear cell B1 of the `Config` tab; the back end makes a new one on the next
call and every device has to be given the new link.

## Adding it to an iPhone

In Safari: open the app, make sure the board shows, then Share > Add to Home Screen > Add.
A home-screen app keeps its own storage, so the first time it opens it asks for the
private link once.

## Changing the icon

iOS caches a home-screen icon by filename. Give the PNG files new names, update
`index.html` and `manifest.webmanifest`, push, delete the old home-screen icon, reload in
Safari and add it again. Icons are full-bleed squares with no transparency.
