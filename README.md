# Family app

A private household app for one family. It installs on a phone's home screen and keeps working offline.

- `index.html`: the app.
- `manifest.webmanifest`, `sw.js`, `icons/`: what makes it installable.
- `supabase/functions/`: server functions.
- `tests/`: checks run on every push.

All data lives in a private database that only signed-in family accounts can reach. This repository holds code only.
