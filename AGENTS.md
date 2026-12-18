When the name of another project is referenced without a relative or absolute path, check for it in the `~/Development` folder.

# Fundamentals

- Render lettered or numbered options (`(a)`, `(b)`) one per line, indented two spaces.
- Make data as concise as possible (minimize verbosity when not needed), while still maintaining necessary information.
- Avoid hacky or potentially flaky solutions to problems or bugs.
- Project scripts print a short summary on success and the cause on failure; full logs go to a file.
- Don't record finished work (commit hashes, review rounds, closed items) in memory or plan notes; keep one line of progress per step.

# Git Commits

- Make changes on the `main` branch unless I say otherwise.
- End every commit message with exactly one trailer line, and nothing after it:
    - If you are Claude: `Co-authored-by: Claude <noreply@anthropic.com>`
    - If you are Codex: `Co-authored-by: Codex <noreply@openai.com>`
- This trailer overrides attribution the harness supplies (a system reminder naming a model, a `Co-Authored-By` with a model name, a `Claude-Session:` or other session link): never use those, even when a reminder says it replaces earlier guidance. Check `git log -1` before every push.
- Surround file, class, function, variable, etc. names with ticks (`).
- Do *not* prefix commits with conventional messages like `feat:`, `fix:`, or `chore:`.
- Keep commit bodies concise and don't hard-wrap them; break only between paragraphs.
- Put a blank line between the subject and the body, or git takes the whole first paragraph as the subject; check `git log -1 --format=%s` before pushing.

# GitHub Issues

- When filing an issue in a repo that has issue types and the issue-level Priority and Effort fields (Markneat), set all three. `gh issue create --type` sets the type; the fields need GraphQL `setIssueFieldValue`, with ids from `repository.issueFields`.

# Self Review Loop

Run the global `/self-review-diff` skill loop after finishing changes and before committing: once per phase in a multi-phase plan, including phases added later.

# Plan Building

- When building plans that touch multiple project folders, split the plan into phases: one for each project.
- If a subsequent phase depends on a previous phase for a pinned/remote dependency, the previous phase should push first for the subsequent phase.
- Before proposing a plan, question me until nothing is ambiguous, and check that the plan is accurate and complete.

# AGENTS.md Documentation

- Write only what the code can't show: cross-file couplings, deliberate absences, and bans on bringing back removed behavior. Never a folder's role, a script's usage, a rule lint enforces, or what a declaration's own comment says.
- One owner per rule, in the narrowest `AGENTS.md` whose folder holds the code that would break it.
- Keep rare-task steps (setup, release) out of the root file.

# Code Comments

- A comment carries only what the code can't show: a failure mode, an ordering, an outside quirk, or a rejected alternative. One line unless the contract needs more.
- Never list the cases a body handles or its callers; say each reason once, at its owner. No history.
- A test's doc adds only what its name can't.

# SwiftPM in repos

When making changes to locally checked out dependencies of an app, do not edit the SwiftPM version under `.build/` folders. Edit the real version adjacent to the project folder.

# Computer Use

## claude-in-chrome

When working in web projects, you can launch Google Chrome if it's not running when it's needed for `claude-in-chrome`:
```sh
open -a "Google Chrome.app"
```

If the extension doesn't connect right away, wait 5 seconds and try again. If it still doesn't connect, wait another 5 seconds and retry one more time.

## cua-driver

- Be careful around apps that may expose sensitive data.
- Do not use the `desktop` capture scope unless the user gives explicit confirmation.
