---
name: open-issue
description: File a new GitHub issue with gh issue create. Use when opening an issue on a repository.
---

# Open Issue

## Steps

### 1. Check gh

`gh repo view` and `gh auth status` must both succeed. Stop and show the error
otherwise.

### 2. Propose the title

`<type>: <summary>`, where `<type>` is a Conventional Commits type. Never a bare
title. Wait for the user to confirm it.

### 3. Check for duplicates

```bash
gh issue list --search "<keywords>" --state all --limit 10
```

Show plausible matches with number, title, and state, and let the user decide
whether to continue.

### 4. Write the body

If the repository has an issue template under `.github/ISSUE_TEMPLATE/`, follow
the one that fits. Writing the body is owned by the **writing-documents** skill
— invoke it and follow its rules. This skill carries no skeleton or format
knowledge of its own. Never invent facts the user did not give.

### 5. Preview and create

Show the title and body in full and loop until the user approves, then:

```bash
gh issue create --title "<title>" --body-file <file>
```

Give the user the issue URL.

### 6. Attach artifacts (optional)

When the issue needs material that is not prose, such as screenshots with
measurements, a mockup, or variants to compare, propose attaching it as an issue
artifact and attach it only after the user agrees. Artifacts need `gh` 2.103.0
or later, and `gh issue artifact` is in preview.

```bash
gh issue artifact create <number> '<file>.html#<name>'
gh issue artifact edit <number> <artifact-number> --body-file <file>.html
```

- **Static HTML.** The preview runs no scripts, so render anything a script
  would build into the file before attaching it.
- **Images inside.** `--attach` is refused for HTML artifacts, so embed images
  as `data:` URIs.
- **Name.** Only letters, numbers, spaces, periods, hyphens, and underscores,
  starting and ending with a letter or number.

## Boundaries

- **No metadata.** Never set or edit labels, assignees, milestones, projects,
  or other fields.
