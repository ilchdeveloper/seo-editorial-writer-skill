# Changelog

All notable changes to this skill are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/), and the project uses [Semantic Versioning](https://semver.org/).

## [2.1.0] - 2026-12-19

### Changed

- Quick requests ("quick one", "just paste it here") now get proportionate research and a compact deliverable instead of the full six-part package (`SKILL.md` step 8, compact layout in `assets/article-package.md`). In the first eval run, a quick chat draft returned the full package after 28 tool calls.
- Verification levels now include "extract only", for fetch tools that return a summary instead of the page. "Read in full" and "read section" now mean reading the source text itself. The first eval run showed that agents could almost never reach "read in full" through a summarizing fetch tool.

### Added

- Three eval cases with fixtures: a refresh that must keep accurate sections and correct outdated ones, a user-supplied statistic that has no source, and a repository with its own front matter, style guide, and internal-link map.

## [2.0.0] - 2026-12-19

### Changed

- Restructured for progressive disclosure. `SKILL.md` now holds only the workflow and integrity rules; detailed guidance moved into `references/` and is read when a step needs it.
- Rewrote the `description` to put the main use case first, add concrete trigger phrases (briefs, outlines, audits, refreshes, meta titles), and cover requests that do not say "SEO".
- Merged the three overlapping "remove filler" checks into a single list in `references/editorial-standards.md`, and folded answer-engine guidance into `references/seo-publishing.md`.
- Moved install and usage documentation to the README, which now lists exact locations for project-level and user-level installs in both Codex and Claude Code.

### Added

- Mode table that maps each request type (full article, brief, audit, refresh) to the steps it needs and the template to deliver with.
- Output templates in `assets/`: editorial brief, full-article package, audit report, refresh log, and source log.
- Source verification levels (read in full, read section, snippet only, user-supplied, background knowledge) and a rule that a snippet alone never supports a claim.
- Rules for untrusted web content, quoting limits, locale and spelling, explicit length requests, and instruction precedence.
- A verification-status line in every deliverable that separates checks done from checks not done.
- `evals/` with four regression cases and one planted-flaw fixture.
- This changelog.

### Unchanged

- The integrity rules: no fabricated facts, sources, experiences, or SEO metrics; no ranking or AI-detector promises; no unverified claims of having checked something.

## [1.0.0]

- Initial single-file release (`SKILL.md` and `README.md`).
