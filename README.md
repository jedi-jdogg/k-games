# K Games

A copy of Baby Cheetah with its own mascots (Big Panda and Baby Panda) and its own saved progress.
Live at https://wornick.games/ (GitHub Pages, custom domain in `CNAME`).

- The playable game is at the top of the repository: `index.html`, `sw.js`, `manifest.webmanifest`, icons and the voice clips (`voice.json`, `voice-learn.json`), plus `states.json`.
- The source is `source/little-fox-trail.html`. After changing it, run `node source/build-app.js` and commit.
- Progress is kept on each device under its own name (`k-games-v1`), separate from Baby Cheetah. The family save server works the same way as Baby Cheetah's; use a different family code for K Games.
- Happy New Year (home screen button, both versions): a clock to midnight, a countdown with fireworks, a quiz and three wishes. It shows from December 26 to January 10 and comes back by itself each year.
