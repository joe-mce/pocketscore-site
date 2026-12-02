# pocketscore-site

The website at https://getpocketscore.com, served by GitHub Pages.

- `.well-known/apple-app-site-association` lets the Pocketscore app open `https://getpocketscore.com/open` links (Universal Links).
- `open.html` is the page such a link shows on a phone without the app. The music is in the part of the link after `#`, which a browser never sends to this site; the page reads it only to hand it to the app on the same phone ("Open in Pocketscore").
- `.nojekyll` makes GitHub Pages serve the `.well-known` folder.
