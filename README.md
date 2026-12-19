# SEO Editorial Writer

A portable Agent Skill for researching, planning, writing, editing, fact-checking, refreshing, and auditing SEO articles. It uses the shared `SKILL.md` format, so the same folder works in **Codex** and **Claude Code**.

**Version:** 2.1.0 (see [CHANGELOG.md](CHANGELOG.md))

## What it does

| Mode | Use it to | Deliverable |
|---|---|---|
| Full article | Research and write a complete SEO article, guide, comparison, or landing page | Brief, SEO metadata, article, sources, publishing notes, limitations |
| Brief or outline | Plan content without writing the full piece | Editorial brief with intent, gaps, angle, and outline |
| Audit | Review an existing article without changing it | Findings by severity with replacement text |
| Refresh | Update an outdated article while keeping what is accurate | Change log with verified replacements |

Guarantees built into the instructions:

- No invented statistics, quotes, sources, experiences, or SEO metrics. Search volume, difficulty, and rankings are reported only when a connected data source supplies them.
- No promises about rankings, traffic, indexing, or AI-detector results.
- It states what it did and did not check, and discloses when research tools were unavailable.
- Article copy stays separate from strategy and publishing notes, so notes are not published by accident.

## Package contents

```text
seo-editorial-writer/
├── SKILL.md                    Core workflow and rules (the only file loaded on every use)
├── references/                 Loaded on demand
│   ├── research-protocol.md
│   ├── editorial-standards.md
│   ├── seo-publishing.md
│   ├── high-stakes-topics.md
│   └── quality-gates.md
├── assets/                     Deliverable templates
│   ├── editorial-brief.md
│   ├── article-package.md
│   ├── audit-report.md
│   ├── refresh-log.md
│   └── source-log.md
├── evals/                      Regression test cases (not loaded by the agent)
├── README.md
└── CHANGELOG.md
```

`SKILL.md` stays short on purpose. The agent reads a reference file only when the step needs it, which keeps context use low.

## Install

Copy the whole `seo-editorial-writer` folder. Keep the folder name; it must match the `name` in `SKILL.md`.

### Codex

| Scope | Location |
|---|---|
| Project (shared via the repository) | `<repo>/.agents/skills/seo-editorial-writer/` |
| User (all repositories) | `~/.agents/skills/seo-editorial-writer/` |

Codex scans `.agents/skills` from the current working directory up to the repository root. Invoke explicitly with `$seo-editorial-writer`; Codex can also select the skill when a task matches its description. If it does not appear, restart Codex and check the location.

### Claude Code

| Scope | Location |
|---|---|
| Project (shared via the repository) | `<repo>/.claude/skills/seo-editorial-writer/` |
| User (all projects) | `~/.claude/skills/seo-editorial-writer/` |

Invoke explicitly with `/seo-editorial-writer`; Claude Code can also load the skill when a request matches its description.

### Copy commands

macOS or Linux, project-level, both tools:

```bash
mkdir -p .agents/skills .claude/skills
cp -R seo-editorial-writer .agents/skills/
cp -R seo-editorial-writer .claude/skills/
```

Windows PowerShell, project-level, both tools:

```powershell
New-Item -ItemType Directory -Force .agents\skills, .claude\skills | Out-Null
Copy-Item -Recurse seo-editorial-writer .agents\skills\
Copy-Item -Recurse seo-editorial-writer .claude\skills\
```

For user-level installs, replace the target with `~/.agents/skills/` or `~/.claude/skills/`. On Windows, `~` is your user profile directory, for example `C:\Users\YourUser\.claude\skills\seo-editorial-writer\`.

If you keep skills in a central repository, keep one canonical copy and sync it into each tool's directory so the two never drift apart.

## Usage examples

```text
$seo-editorial-writer Research and write a 1,500-word article targeting "best database migration strategy" for a technical audience in Canada. Cite primary sources and save it as content/database-migration-strategy.md.
```

```text
/seo-editorial-writer Audit this existing article for search intent, factual accuracy, content gaps, and AI-style filler. Suggest specific rewrites; do not change the file yet.
```

```text
/seo-editorial-writer Refresh this article using current official documentation. Preserve accurate sections, verify every changed claim, and list what changed.
```

```text
$seo-editorial-writer Build a content brief and outline for "how to season a cast iron skillet". Do not write the article yet.
```

Tell the skill the target country, language, audience, and any internal URLs up front. It will ask only when a missing detail would materially change the article, and will otherwise state its assumptions.

## Testing

`evals/` holds seven regression cases that check the behaviors that matter most: no invented SEO metrics, a read-only audit that finds planted flaws, a chat-only draft that creates no files, careful handling of a health topic, a refresh that keeps accurate sections, an unsupported statistic supplied by the user, and following a repository's own conventions. Each case has a `prompt.md`, a `case.yaml` describing a good result, and one-line graders; cases with input files also have a `files/` folder and a `place-files.sh`.

Run a case by hand by pasting its `prompt.md` text (below the settings block) into an agent with the skill installed, then check the result against its graders. If you use a recent version of Claude Code, the same layout can be run with:

```bash
claude plugin eval . --allow-tools Write,Edit,Bash --scaffold
```

Run it from the skill folder. These are real model runs and are billed as usual. Re-run the cases after any change to `SKILL.md` or the references.

## Customizing

- **Brand voice or house style:** keep it in your repository's brand guidelines or content docs, not in this skill. The skill reads them in step 1 and gives them precedence over its style defaults.
- **Slop patterns, checklists, templates:** edit the file in `references/` or `assets/`. Keep `SKILL.md` short.
- **Description:** the `description` in `SKILL.md` decides when the skill triggers. Claude Code truncates a skill's `description` plus any `when_to_use` text at 1,536 characters in its listing, so put the key use case first.

## Portability notes

- The skill uses only the common `name` and `description` frontmatter fields plus Markdown instructions, so it does not depend on tool-specific features.
- It does not assume a particular search provider, SEO platform, browser, MCP server, or analytics account. It tells the agent to use whatever relevant tools are actually available and to disclose gaps.

## Versioning

Semantic versioning, recorded in [CHANGELOG.md](CHANGELOG.md): major for changes in behavior or output contract, minor for new capabilities, patch for wording fixes.
