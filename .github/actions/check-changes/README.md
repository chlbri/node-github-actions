# check-changes

A composite GitHub Action that reports whether `*.ts`, `*.js`, `*.jsx`, `*.mjs`, `*.cjs`, `*.md`, `*.json`, `*.yaml`, or `*.yml` files changed inside a given package path or across the whole repository. Changes to `pnpm-lock.yaml` (at any folder depth) are ignored and never count as relevant on their own. Extension matching applies at any folder depth (like `**/*.ts`), not just the repository root.

## Description

This action:

- checks out the repository with full history (`fetch-depth: 0`)
- resolves the commit to diff `HEAD` against:
  - `github.event.pull_request.base.sha` for `pull_request` / `pull_request_target`
  - `github.event.before` for `push` (ignoring the all-zero SHA of new branches/tags)
  - `HEAD~1` otherwise, or every tracked file when there is no parent commit
- scopes the changed files to `inputs.package` when set, otherwise to the entire repository
- sets the `relevant` output to `true` when at least one matching file changed

## Inputs

- `package` (optional): Repo-relative path of the package to scope the check to. Empty or `.` checks the whole repository.

## Outputs

- `relevant`: `'true'` when at least one matching file changed, otherwise `'false'`.

## Usage

```yaml
- name: Check relevant changes
  id: filter
  uses: chlbri/node-github-actions/.github/actions/check-changes@main
  with:
    package: packages/my-package

- name: Publish
  if: steps.filter.outputs.relevant == 'true'
  run: echo "Publishing"
```
