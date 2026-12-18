# pando-library — the verified picture archive

This repository is **not** a mirror of the live library. It holds only the pictures that passed the
eye check: a model looked at each picture and confirmed it shows the word.

- `manifest.json` and `credits.json` here describe exactly the pictures in `img/`.
- The live library the app reads is the Cloudflare worker, and it still carries older pictures that
  have not been re-checked yet, so the worker and this repository deliberately differ. Do not "fix"
  the difference by copying the worker's files here.
- Each night the newly verified pictures are added.

The full pre-deletion state of the library (754 words, version 20261218) is kept outside this
repository in the working copy at ~/libhost/backups/, and in the local git history of the machine
that built it.
