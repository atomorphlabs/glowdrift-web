# Glowdrift (web)

The playable, installable web version of Glowdrift by Atomorph Labs.

- Play: https://atomorphlabs.github.io/glowdrift-web/
- Install on Windows: open the link in Edge or Chrome and choose **Install app** (address bar icon, or Settings in the game).

These files are generated. Do not edit them here: change the game in the `glowdrift` repo and run `npm run build:web`, then copy `site/` here.

Support: atomorphlabs@gmail.com

`app-version.json` is NOT generated: it controls update prompts in the Android/iOS app (`minimum` = forced update, `latest` = optional update). Keep it when copying a new `site/` build here, and only raise the numbers once that version is live in the store.

`home/` is NOT generated either: it is the landing page (https://atomorphlabs.github.io/glowdrift-web/home/). Keep it, and keep the rule in `sw.js` that leaves pages other than the game alone, when copying a new `site/` build here. Texts in six languages are in `home/text.js`; the character, world and Insights images in `home/img/` are rendered from the game.
