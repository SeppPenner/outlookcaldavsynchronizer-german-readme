# Project rules for Claude

## What this is

outlookcaldavsynchronizer-german-readme holds the German translation of the README of the
Outlook CalDav Synchronizer project. There is no code and no build step, the repository is
documentation. `README.md` is the translated text, `License.txt` is the upstream AGPL license.

## Editing it

- `README.md` is a translation. Its content is intentionally German, that is the whole purpose of
  this repository, so the English writing rule below applies to commit messages, not to the document.
- Keep the structure aligned with the upstream README so the translation stays comparable.

## Known quirks

- **The tags mirror the upstream version** (`4.5.0`, `4.2.0`, ...), they do not follow an independent
  scheme. When you track a new upstream README, tag with the matching upstream version number.

## Writing style

- Commit messages are written **in English only**: short, precise subject line, explanatory body when
  needed.
- **No em dashes or en dashes** in commit messages. Use a regular hyphen, comma, colon, parentheses
  or a separate sentence.
- The translated document is German and uses real umlauts and ß throughout, never ASCII
  transliterations such as `ae`, `oe`, `ue` or `ss`.

## Git

- **Never amend a commit.** Write a follow-up commit instead. The tags sit on exact commits, keep the
  history append-only.
