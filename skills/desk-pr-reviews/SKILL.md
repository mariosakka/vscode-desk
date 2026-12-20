---
name: desk-pr-reviews
description: >-
  Use after reading or inspecting a GitHub pull request when the Desk extension
  and its MCP server are available. Explains the test plan first, then records
  the review as a page in a "PR reviews" book in Desk.
agents: all
version: 1
---

# Desk PR reviews

Requires the Desk MCP server (tools named `mcp__vscode-desk__*` in Claude Code). Use it together with a PR-inspection skill that fetches the PR, its linked issue and its comments.

## Reading existing pages

There is no `get_page` tool. The page tools are `list_pages`, `create_page`, `update_page` and `delete_page`. To read a page, use `list_pages` (with `scope: "global"` or `scope: "workspace"`) to find its name, then read the file directly:

```
~/.desk/global/pages/<book-slug>/<name>.desk
~/.desk/workspaces/<workspace-name>/pages/<book-slug>/<name>.desk
```

## Explain the test plan first

Before creating the page or doing anything else, tell the user how you plan to test the changes and why:

1. **What changed**: which files and layers are affected (client, server, both, migrations).
2. **What you will test**: the happy path, the edge case the PR fixes, regression risks in adjacent code.
3. **How you will test it**: manual steps, a specific test suite, an endpoint call, a UI flow.
4. **Why that coverage is enough**: why these tests would catch a regression.

Keep it to a few bullets so the user can approve it or ask for more.

## Add a page to the PR reviews book

After inspecting a PR, add a page for it without waiting to be asked. Never create a standalone page: `create_page` needs `filename` in `bookSlug/page.desk` format.

1. Call `list_books` to find the PR reviews book's slug (for example `pr-reviews`). If it does not exist, create it once with `create_book` (title "PR reviews") and reuse that slug for every PR.
2. Fetch the PR and its source issue in parallel, then call `create_page` with `filename: "<book-slug>/pr-{NUMBER}-{kebab-slug}.desk"`.
3. Call `get_page_template` first to see the available CSS classes.

Required sections, in this order:

1. **Why this existed** (`icon: 🔍`): the backstory. What was broken or missing, which earlier PRs or issues led here, why the old behaviour was wrong. Add a callout for a non-obvious root cause. Link related PRs and issues.
2. **What changed** (`icon: ✏️`): a table of every changed file with a one-line description. End with a tip callout holding `+lines / -lines` and a one-line scope summary.
3. **How it flows** (`icon: ⚡`): a `.flow` diagram of the sequence from trigger to request, response and user-visible result.
4. **Source pointers** (`icon: 📂`): a table mapping "what" to the exact file path, covering server-side definitions and client entry points. Include the error-code file when relevant.
5. **What is still open** (`icon: 🔮`): only when the source issue is still open or the PR is a partial fix. List the remaining acceptance criteria and link the issue.

Page filename: `pr-{NUMBER}-{kebab-slug}.desk` inside the PR reviews book, for example `pr-reviews/pr-123-address-validation.desk`.

Eyebrow: `Fix · {Layer} · {Feature}`. Subtitle: one sentence on what the PR does and the mechanism it handles.
