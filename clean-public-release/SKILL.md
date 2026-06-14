---
name: clean-public-release
description: Prepare a repository for public release by creating a clean temporary copy with a single public commit, excluding internal files. Use when publishing or open-sourcing a repo, creating a public snapshot, or preparing a repository for external distribution.
---

# Clean Public Release

## Overview

Create a clean, public-ready copy of a repository with exactly one initial commit. The source repository is never modified. A temporary copy is assembled from an allowlist of public-safe paths, a fresh git repo is initialized in that copy, and a single commit is created. Pushing to the public remote requires explicit user confirmation.

**Never publish local intermediate history.**

## Workflow

### 1. Identify source and target

- Confirm the source repository path and current branch.
- Confirm the public remote URL and target branch (e.g., `origin main`).

### 2. Build the public-safe allowlist and denylist

Assemble the public copy from explicitly public-safe paths where practical. The denylist is a backstop safety net, not the only filter.

**Allowlist**: Only include paths that are safe for public consumption. When building the copy, explicitly copy known-safe directories and files rather than copying everything and removing unwanted items.

**Denylist** (covers anything that may have been missed):

| Category | Paths |
| --- | --- |
| Internal tooling | `AGENTS.md`, `.codex/`, `.codex-local/`, `.mimocode/` |
| Secrets / local config | `.env`, `.env.*`, `credentials.json`, `secrets/` |
| Build output | `dist/`, `build/`, `node_modules/`, `*.tar.gz` |
| Logs / temp files | `*.log`, `tmp/`, `temp/`, `.DS_Store` |
| Machine paths | Any absolute paths referencing local users or home directories |

### 3. Create a clean temporary copy

```bash
# Create a temporary directory for the public copy
PUBLIC_DIR=$(mktemp -d /tmp/clean-public-release-XXXX)
# Copy only allowlisted paths (excluding denylisted items as a backstop)
rsync -av --exclude='.git' --exclude='AGENTS.md' --exclude='.codex/' \
  --exclude='.codex-local/' --exclude='.mimocode/' --exclude='.env' \
  --exclude='node_modules/' --exclude='dist/' --exclude='build/' \
  --exclude='*.log' --exclude='.DS_Store' \
  <source-repo>/ "$PUBLIC_DIR/"
```

### 4. Initialize a fresh repository

```bash
cd "$PUBLIC_DIR"
git init
git branch -M main
git add -A
git commit -m "Initial public release"
```

### 5. Validate the public copy

Before pushing, validate the clean copy:

- Run any available skill or project validators against the public copy.
- Search for sensitive strings across all files in the copy:

```bash
rg -n '<SENSITIVE_TERM>' "$PUBLIC_DIR" || echo "No matches found"
```

Repeat for each term that must not appear (local paths, internal references, unfinished markers, etc.).

### 6. Configure non-interactive SSH (if needed)

If the public remote requires SSH authentication, set up non-interactive SSH so that prompts do not block execution:

```bash
export GIT_SSH_COMMAND='ssh -o BatchMode=yes -o ConnectTimeout=15'
```

### 7. Confirm with user and push

```bash
# Add the public remote
git remote add origin <public-remote-url>

# Fetch the remote's current main to avoid stale refs
git fetch origin main

# Show what will be pushed
git log --oneline

# Push ONLY after explicit user confirmation
git push --force-with-lease origin HEAD:main
```

**Never push without explicit user approval.**

### 8. Clean up (only after successful push)

```bash
rm -rf "$PUBLIC_DIR"
```

If the push fails, keep the public copy at `$PUBLIC_DIR` for inspection and debugging.

The source repository remains completely untouched throughout this process.

## Safety Rules

- The source repository is never modified; all work happens in a temporary copy.
- A fresh git repo is initialized in the copy; no local history is carried over.
- Exactly one initial public commit is created.
- Force push only after explicit user confirmation.
- All removed paths are logged for audit.
- Sensitive string search must return zero hits before any push.
- Cleanup happens only after a successful push; on failure, the public copy is preserved.

## Notes

- Adjust the allowlist and denylist based on project specifics.
- For large repos, consider using `git archive` or `rsync` with exclude patterns instead of full clone.
- Always verify the public copy has no references to internal tools, machine paths, or credentials before publishing.
