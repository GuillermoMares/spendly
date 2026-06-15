# GitHub Upload Notes

Repository:

- Local path: `C:\Users\gmares003\Repositories\expense-tracker`
- GitHub remote: `https://github.com/GuillermoMares/spendly.git`
- Main branch: `main`

## Normal upload workflow

Use this flow after editing files:

```powershell
git status --short --branch
git add .
git commit -m "Describe the change"
git push
```

Before committing, verify that generated or private files are not staged. The repository should not upload:

- `venv/`
- `expense_tracker.db`
- `__pycache__/`
- `.env`
- `.DS_Store`

These are already covered by `.gitignore`.

## Current branch setup

Local `main` tracks `origin/main`, so after a normal commit, `git push` should upload to GitHub.

Useful checks:

```powershell
git status --short --branch
git branch -vv
git remote -v
```

## If `git push` fails

First retry the normal push:

```powershell
git push
```

If GitHub returns an HTTP 503 or `git-receive-pack` error, do not create random temporary files in the repository. Check the remote branch first:

```powershell
git ls-remote origin refs/heads/main
```

If local and remote history differ, fetch before deciding what to do:

```powershell
git fetch origin main
git status --short --branch
git log --oneline --decorate --graph --max-count=10 --all
```

Only use API-based upload workarounds when normal Git push is blocked and the user approves network/authenticated actions. If an API workaround creates a temporary initialization commit, replace `main` with the real project commit before finishing, and verify the final file list does not contain `.codex-init`.

## Verification after upload

After pushing, confirm GitHub has the expected branch:

```powershell
git ls-remote origin refs/heads/main
git status --short --branch
```

The working tree should be clean, and `main` should be even with `origin/main`.
