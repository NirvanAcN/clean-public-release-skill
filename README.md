# Clean Public Release Skill

A Codex skill for preparing repositories for public release by creating a clean temporary copy with a single public commit, excluding internal files.

## Overview

This skill helps you create a clean, public-ready copy of a repository with exactly one initial commit. The source repository is never modified. A temporary copy is assembled from an allowlist of public-safe paths, a fresh git repo is initialized in that copy, and a single commit is created.

## Installation

```bash
# Clone the repository
git clone git@github.com:NirvanAcN/clean-public-release-skill.git /tmp/clean-public-release-skill

# Install the skill into your local Codex skills directory
cp -R /tmp/clean-public-release-skill/clean-public-release ~/.codex/skills/

# Clean up the temporary clone
rm -rf /tmp/clean-public-release-skill
```

## Usage

```bash
# Use the skill with Codex
$clean-public-release
```

When activated, the skill will:

1. Identify your source repository and target public remote
2. Build a public-safe allowlist and denylist of files
3. Create a clean temporary copy with only allowlisted files
4. Initialize a fresh git repository with a single commit
5. Validate the copy for sensitive information
6. Push to the public remote after confirmation

## Workflow

### 1. Identify source and target

- Confirm the source repository path and current branch
- Confirm the public remote URL and target branch (e.g., `origin main`)

### 2. Build the public-safe allowlist and denylist

The skill assembles the public copy from explicitly public-safe paths:

**Allowlist**: Only include paths safe for public consumption

**Denylist** (safety net):
- Internal tooling: `AGENTS.md`, `.codex/`, `.codex-local/`, `.mimocode/`
- Secrets: `.env`, `.env.*`, `credentials.json`, `secrets/`
- Build output: `dist/`, `build/`, `node_modules/`, `*.tar.gz`
- Logs/temp files: `*.log`, `tmp/`, `temp/`, `.DS_Store`
- Machine paths: Any absolute paths referencing local users

### 3. Create a clean temporary copy

```bash
PUBLIC_DIR=$(mktemp -d /tmp/clean-public-release-XXXX)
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

```bash
# Search for sensitive strings
rg -n '<SENSITIVE_TERM>' "$PUBLIC_DIR" || echo "No matches found"
```

### 6. Push to public remote

```bash
export GIT_SSH_COMMAND='ssh -o BatchMode=yes -o ConnectTimeout=15'
git remote add origin <public-remote-url>
git fetch origin main
git push --force-with-lease origin HEAD:main
```

### 7. Clean up (only after successful push)

```bash
rm -rf "$PUBLIC_DIR"
```

## Safety Rules

- The source repository is never modified
- A fresh git repo is initialized with no local history
- Exactly one initial public commit is created
- Force push only after explicit user confirmation
- All removed paths are logged for audit
- Sensitive string search must return zero hits before any push
- Cleanup happens only after a successful push

## Validation

Validate the skill installation:

```bash
python3 ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py ~/.codex/skills/clean-public-release
```