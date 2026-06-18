# hello-frontend

> **C2 test fixture** — simple React hello-world app.

This repository exists solely as a test fixture for the paircoder-c2 engage
pipeline. It provides a minimal React application with clean git history so
that `git bundle` snapshots can be generated and used in automated tests.

## Purpose

- Used by `tests/c2/fixtures/hello-frontend.bundle`
- Validates that engage can operate on a frontend-style repo
- Kept intentionally minimal — do not add production dependencies

## Structure

```
src/
  App.js          — main component
  index.js        — entry point
public/
  index.html      — HTML shell
package.json      — dependencies
.paircoder/       — paircoder scaffold
```

## Regenerating the bundle

```bash
git clone git@github.com:BPSAI/hello-frontend.git /tmp/hf
cd /tmp/hf
git bundle create hello-frontend.bundle --all
cp hello-frontend.bundle <paircoder-c2>/tools/cli/tests/c2/fixtures/
```
