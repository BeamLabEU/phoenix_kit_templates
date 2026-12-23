# phoenix_kit_templates

A dependency-free renderer for message templates, with a file API for the
host's override files (`PhoenixKit.Templates.Overrides`). `phoenix_kit` depends
on this package, so it depends on neither PhoenixKit nor Gettext; keep it that
way.

## Checks

```bash
mix format
mix credo --strict
mix dialyzer
MIX_ENV=test mix test
```

## No user interface

The package has no LiveView code, no markup and no JavaScript, and no
dependency on `phoenix_live_view`. The editor of the override files is
`phoenix_kit_templates_editor`, a PhoenixKit module built on `Overrides`' write
API; the component this package carried up to 0.2.6
(`PhoenixKit.Templates.Editor`, with its `PhoenixKit.Templates.CSP` helper) was
removed in favour of it. Do not add a UI here: it would need PhoenixKit (for
permissions, routes, translations), and PhoenixKit depends on this package.

## Review files

- **Review files** (same rule as `phoenix_kit` core). Where a review goes depends on what was reviewed:

  | What was reviewed | Where the review goes |
  |---|---|
  | One pull request | `dev_docs/pull_requests/{year}/{pr_number}-{slug}/{AGENT}_REVIEW.md` |
  | A release (everything since the last release, before the next) | `dev_docs/release_reviews/{version}/{AGENT}_REVIEW.md` |
  | Anything else (direct commits, a batch of merges, a topic, a week) | `dev_docs/reviews/{YYYY-MM-DD}-{topic}/{AGENT}_REVIEW.md` |

- ⚠️ **`dev_docs/pull_requests/` holds pull requests only.** Every folder in it starts with a real PR number. A review of anything that is not one PR goes to `release_reviews/` or `reviews/`. A review of several PRs at once writes one file per PR there and its summary in `reviews/`.
- **Only `pull_requests/` has a `{year}/` level.** `release_reviews/` is by version (`1.2.0`, no `v`), `reviews/` by the day of the review and a topic (`2026-11-05-direct-commits`).
- **A release review is filed under the version it is for**, not under a date. The folder is made when the first review is written, and is used by every agent reviewing that release.
- **Each agent writes its own file** (`CLAUDE_REVIEW.md`, `CODEX_REVIEW.md`, `GEMINI_REVIEW.md`, …) and never edits another agent's. A second review of the same thing by the same agent is a new section in its own file, or a file with the date in its name (`CODEX_REVIEW_2026-11-21.md`). `FOLLOW_UP.md` beside the reviews records how each finding was resolved.
- **A review is written to its file, not only said in the chat.** A review that fixed things names the commits.
- **Severities:** `BUG - CRITICAL/HIGH/MEDIUM`, `IMPROVEMENT - HIGH/MEDIUM`, `NITPICK`.
