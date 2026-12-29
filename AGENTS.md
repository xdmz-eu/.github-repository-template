# Repository guidance

Rules for AI tools and contributors. Add project-specific rules below the general ones.

## Git

- Work on a branch and open a pull request. Never push directly to `main`.
- Name branches created by AI tools `<tool>/<topic>`: the tool's own prefix, then two to four English words in kebab-case that say what the work is about, such as `save-backup`. Rename generated names such as `<tool>/project-thread-x7k2p9` before the first push.
- Write commit messages and pull request titles in English. Give every commit a short body that says what changed and why.
- Sign every commit with the configured key. Never bypass signing. If signing fails, leave the changes uncommitted and say so.
- Never force-push and never rewrite pushed history.

## Content

- Never commit secrets, credentials or personal data.
