---
name: "pr-description"
description: "Write the pull request description for the current branch of this repository, following .github/pull_request_template.md and the constitution's PR rules (test-first commit order, deviations, no report content). Use whenever the user asks to write, draft, update or fix a PR description, PR body or PR summary for this repo, or is about to open a PR here."
user-invocable: true
disable-model-invocation: false
---

## User Input

```text
$ARGUMENTS
```

Consider the user input before proceeding (if not empty). It may name a PR number, a base
branch, or points the description must cover.

## Goal

Produce a PR description for this repository (`hackathon26-xsl-transform-cli`) that:

1. uses exactly the sections of `.github/pull_request_template.md`, in that order;
2. lets a reviewer verify the constitution from the description and the git history alone;
3. states only facts you checked in this session.

This skill writes the description. It does not push, open or edit a PR unless the user
approves that step after seeing the text.

This skill is for this repository only. It never applies to the UnityReports repos.

## Step 1: Read the sources

Read these at run time. Never rely on a remembered copy, because each of them can change.

- `.github/pull_request_template.md`: the section headings to use, verbatim and in order.
  Any comment or hint text in the template is guidance; do not copy it into the output.
- `.specify/memory/constitution.md`: especially "Development Workflow" (the test commit
  must predate the implementation commit) and "Governance" (any deviation from a Core
  Principle must be justified in the PR description).
- `.claude/CLAUDE.md`: documentation style (no em dashes).

## Step 2: Work out the change

1. Current branch: `git branch --show-current`.
2. Base branch, in this order:
   - the base the user named, or the base of the existing PR
     (`gh pr view --json number,baseRefName,title,body,url`);
   - otherwise the Git Flow target: `feature/*` and `docs/*` go to `develop`;
     `release/X.Y.Z` goes to `main` (and back to `develop`); `hotfix/X.Y.Z` goes to `main`.
     If `.github/scripts/branch-rules.sh` exists, run
     `bash .github/scripts/branch-rules.sh <branch> <base>` to confirm the pair is allowed.
   - If the base is still unclear, ask the user.
3. Fetch first (`git fetch origin`), then compare against `origin/<base>`:
   - `git log --oneline --reverse origin/<base>..HEAD`
   - `git diff --stat origin/<base>...HEAD`
   - `git diff origin/<base>...HEAD` for the parts you need to understand.
4. If `git status --short` shows uncommitted or untracked changes, tell the user: they are
   not part of the PR. Do not describe them as if they were.
5. Find the spec the branch belongs to (`specs/NNN-*/` or `.specify/`, from the branch name
   `feature/NNN-name`) and the task IDs the commits cite (for example `T056-T058`). Read the
   matching entries in `tasks.md` so the description names the right tasks and phase.

## Step 3: Check the constitution items

Collect these facts before writing. Each one goes into "What" when it applies.

- **Test first (Principle I).** For every CLI command or engine behavior the PR adds or
  changes, find the test commit and the implementation commit and confirm the test commit
  is older. Cite both short hashes. If the order is wrong or a test changed after the
  implementation, say so plainly and give the reason; do not hide it.
- **Deviations (Governance).** Any departure from a Core Principle, with its justification.
  If there is none, say nothing about it.
- **Report data (Principle VI).** Never put real report content in the description: no
  output XML from the UnityReports repos, no client names, no input file contents. Counts,
  file names of committed fixtures, and pass or fail results are fine.
- **Report repos (Principles III, VII).** If the PR touches how the tool writes to or
  pushes from report repos, state what protects them (tests use temporary copies, nothing
  pushes without approval).
- **Dependencies (Principle V).** If a package version or lockfile changed, name the
  package and the pinned version.
- **CI (HACKATHON.md).** If a workflow changed, confirm it still runs on `pull_request`
  only, with `concurrency` cancel, `timeout-minutes` and `ubuntu-latest`.

## Step 4: Write the description

Use the template headings exactly. With the current template that is `## What` then
`## How to test`; if the template has other sections, fill each one the same way.

**What**

- Open with one or two sentences: what the PR delivers, with the spec and task range
  (for example "User Story 2 of spec 001, tasks T053 to T058: the `run` command.").
- Then a short list of the changes a reviewer must know about, grouped by area. Prefer
  behavior over file names; name files or types only where the reviewer needs them.
- Then the commit trail: the test commit and the implementation commit with their short
  hashes, plus any other commit worth calling out (fixes to earlier phases, spec updates).
- Then, only if they apply: deviations and their justification, known gaps, follow-ups,
  and anything the reviewer must decide or check (an assumption, a pending spec decision).
- Add a `### Constitution` or `### For review` sub-heading only when there is enough to
  justify one; otherwise keep those points in the list.

**How to test**

- Give the commands a reviewer runs, in a fenced `bash` block, in the order to run them.
  Prefer the repository's standard sequence and adjust it to the PR:

  ```bash
  dotnet restore opal-reports.slnx --locked-mode
  dotnet build opal-reports.slnx --no-restore -warnaserror
  dotnet test --solution opal-reports.slnx --no-build
  ```

  Add any command the PR introduces (for example an `opal-reports` invocation against the
  fixture repository under `tests/fixtures/`), with its expected result as a comment.
- Then report what was actually run and its result, with OS and counts (for example
  "Windows: 512 total, 509 passed, 3 Linux-only skipped"). Only include results you saw in
  this session or that the user gave you. If something was not run (Linux, real-report
  parity, the Visual Studio spot check), say it was not run instead of leaving it out.
- Never point a test command at a real UnityReports clone in a way that could change it.

**Style**

- No em dashes anywhere. Use a period, comma, colon or parentheses.
- Plain, short sentences. Use the same term for the same thing throughout.
- Code identifiers, commands, paths, branch names and hashes in backticks.
- No marketing tone, no emoji other than the attribution line.
- End the description with a blank line and then this line, exactly:

  ```
  🤖 Generated with [Claude Code](https://claude.com/claude-code)
  ```

**Title** (only if the PR has none yet or the user asks): a conventional-commit style
title that matches the recent history, for example
`feat: US2 run command (T053-T058)`.

## Step 5: Check before showing it

Go through this list and fix the text until every item holds:

- [ ] Headings match the template exactly, in order, and nothing from the template is left
      empty.
- [ ] Every hash, task ID, count and command appears in the git log, `tasks.md` or this
      session's output.
- [ ] Test-first order is stated with both hashes for each command or engine change.
- [ ] No em dash (search the text for U+2014).
- [ ] No real report content.
- [ ] Attribution line is the last line.

## Step 6: Hand it over

1. Show the title (if any) and the full description to the user in a fenced `markdown`
   block, so it can be copied as is.
2. Also write it to the session scratchpad as `pr-body.md` and give the full absolute path.
3. Ask whether to apply it. Only after the user says yes:
   - existing PR: `gh pr edit <number> --body-file <path>` (and `--title` if they approved
     a new title);
   - no PR yet: confirm the branch is pushed (pushing needs its own approval), then
     `gh pr create --base <base> --title "<title>" --body-file <path>`.
   Never merge, and never push to `main` or `develop` directly.
4. If the PR is meant to keep the test-first order visible, remind the user to merge with
   a merge commit, not squash or rebase.
