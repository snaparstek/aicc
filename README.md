# AICC launcher

A one-page launcher for the AI Command Center board, so it can live on an
iPhone home screen with a proper icon.

The board itself is a Google Apps Script web app. Google wraps those pages in
its own outer page, and `HtmlService` cannot add an `apple-touch-icon` link, so
an Apps Script URL added to an iPhone home screen gets no icon. This page is
plain static HTML on GitHub Pages, so it carries the icon tags itself.

Published at <https://snaparstek.github.io/aicc/>.

## Notes

- The page redirects straight to the board **unless** opened with `?add`. An
  unconditional redirect means Safari has left the page before you can open
  Share. With `?add` the page stays, and rewrites its address back to the plain
  one, so the home-screen tile saves the plain address and opens the board directly.
- `apple-mobile-web-app-capable` and a web manifest **are** set. A first version left
  them off to avoid the separate cookie storage iOS gives a home-screen app, but
  without them the iPhone would not pick up the icon. The board link therefore
  opens with `target="_blank"`, which sends it out to Safari proper, where the
  existing Google sign-in applies.
- Icons are full-bleed squares with no transparency and no rounded corners; iOS
  rounds them itself and turns transparency black.
- iOS caches a home-screen icon by filename. To change it, give the PNG a new
  name, delete the old home-screen icon, reload in Safari, and add it again.

## Adding it to an iPhone

In Safari: open <https://snaparstek.github.io/aicc/?add>, then Share > Add to Home Screen > Add.
