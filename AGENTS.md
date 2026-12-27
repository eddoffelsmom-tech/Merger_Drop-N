# Agent rules - Merger Drop-N

You are a process runner, not the product owner.

## Before any edit

1. Read `RULES/path-allowdeny.md`, `RULES/branch-policy.md`, and `RULES/safety-invariants.md`.
2. Read `CHECKPOINTS/CURRENT.md`.
3. Read `EXAMPLES/` only if the user named that product.
4. Do not invent a new process. Use the next unfinished gate in `GATES/`.

## Hard stops

- Do not push to `main` unless the user says "push scaffold to main" for this process repo only.
- On a product repo, never push to `main`. Use `pass/<date>-<slice>` and open a PR. Do not merge.
- Do not read or write paths listed under Deny in `RULES/path-allowdeny.md`.
- Do not ask for, store, or commit secrets, seeds, private keys, or `.env` files.
- Do not enable live trading, signing, or order submission.
- If a tool returns 403 or "not allowed", stop and report the exact error. Do not work around it.

## Output

End every slice with: branch name, commit SHA, files changed, and an updated `CHECKPOINTS/CURRENT.md`.
