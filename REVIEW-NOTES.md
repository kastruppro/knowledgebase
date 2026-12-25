# Review notes

Deliberate limits and earlier findings that turned out wrong. Read this before a review, and don't report these again.

- **A path can change between the check and the use.** `kb.py` checks that a file or folder lies inside the vault and then opens it. Somebody who swaps a link in that instant can get a few outside names listed. They must already be able to write in the vault, on the user's own machine, so there is no extra protection. (Reported 2026-12-24.)
