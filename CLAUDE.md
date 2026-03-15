# CLAUDE.md

This file provides context for AI assistants working in this repository.

## Repository Overview

A Git practice repository (`git-practice`) created to learn and experiment with Git workflows. The README (in Japanese) describes it as a "Git practice created with GPT's guidance" (GPTに教わって作ったGITプラクティス), dated 2025-06-15.

## Codebase Structure

```
git-practice/
├── CLAUDE.md      # This file
├── README.md      # Project description (Japanese)
└── main.py        # Simple Python script demonstrating branch history
```

### `main.py`

A minimal Python script whose content reflects the Git branch history:

```python
print('Hello from main')    # Added on main branch
print('branch1')            # Added via branch1 (merged into main)
print('This is from branch2')  # Added in a later commit (labeled B2)
```

## Git History & Branch Conventions

The repo has been used to practice these Git operations:

| Commit | Description |
|--------|-------------|
| `f2fb1d8` | Initial commit on main |
| `3371788` | Added a commit |
| `94bbf82` / `886668d` | Work on `branch1` |
| `43c6b16` | Merge `branch1` into main |
| `840c7e1` | Further branch1 work |
| `ada880a` | Added B2 content |
| `a832bfa` | Created README.md |

**Active branches:**
- `master` — main development branch (local default)
- `origin/main` — remote main branch
- `claude/add-claude-documentation-jCHTc` — current AI session branch

## Development Workflow

Since this is a learning/practice repo, there are no build systems, test suites, or linters configured. The workflow is entirely Git-focused:

1. Make changes to files (currently just `main.py`)
2. Stage with `git add`
3. Commit with `git commit -m "descriptive message"`
4. Push to remote with `git push -u origin <branch>`

## Conventions for AI Assistants

- **Branch naming**: Claude/AI work branches use the pattern `claude/<description>-<sessionId>`
- **No tests to run**: There is no test suite; skip test-related steps
- **No build step**: Plain Python — no compilation or packaging needed
- **Commit messages**: Use short, descriptive English messages (existing commits use imperative style, e.g., "Add comit", "Create README.md")
- **Language**: Code and commits are in English; README is in Japanese — preserve both conventions
- **Minimal changes**: This is a practice repo; avoid over-engineering or adding unnecessary structure
