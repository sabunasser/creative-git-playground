# 🎨 Creative Git Playground

A tiny design project used to demo **Git for designers**.
Open `index.html` in a browser to see the "poster" — every change you commit shows up there.

## What's inside

| File | What it is |
|------|------------|
| `index.html` | A one-page poster / landing page |
| `styles/tokens.css` | Design tokens: colours, type, spacing |
| `styles/main.css` | Layout and component styles |
| `assets/logo.svg` | A simple vector logo |
| `copy/headlines.md` | Marketing copy, easy to edit and diff |

## Git cheat-sheet for designers

| Design idea | Git term | Command |
|-------------|----------|---------|
| Save a version with a note | commit | `git add . && git commit -m "note"` |
| See what changed | diff | `git diff` |
| Version history | log | `git log --oneline --graph` |
| Try an idea without breaking the main design | branch | `git switch -c idea/dark-mode` |
| Bring an idea into the main design | merge | `git switch main && git merge idea/dark-mode` |
| Undo uncommitted changes to a file | restore | `git restore styles/tokens.css` |
| Go back to an earlier version (safely) | revert | `git revert <commit>` |
| Label a release | tag | `git tag v1.0` |
