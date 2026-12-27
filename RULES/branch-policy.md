# Branch policy

## Process repo

- Default branch: `main`
- Docs and prompts may land on `main` only when the owner asks with the exact instruction `push scaffold to main`.
- Otherwise, create `pass/YYYYMMDD-short-slice`, push it, and open a pull request.
- Do not merge.

## Product repo

- Models do not commit to `main`.
- Branch name: `pass/YYYYMMDD-short-slice`
- One slice per branch.
- Open a pull request. Leave it for a human to merge.
- Do not force-push.

## Before editing

```powershell
git checkout main
git pull origin main
git checkout -b pass/YYYYMMDD-short-slice
```
