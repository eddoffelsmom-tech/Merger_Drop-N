# Merger Drop-N

Process repository. Not an app.

A model opens this repo, reads `AGENTS.md`, then runs the next gate. Product code lives in a separate repo.

## How to use

1. Point the coder at this repo.
2. Tell it which product repo it may touch (example: `eddoffelsmom-tech/XRPL-Sentinel---Master-Control`).
3. It reads `CHECKPOINTS/CURRENT.md` and continues from there.
4. It works only on a `pass/` branch and opens a pull request. It does not merge.

## Layout

| Path | Role |
|------|------|
| `AGENTS.md` | Rules every model must follow |
| `RULES/` | Paths, branches, safety |
| `GATES/` | Prompts to paste, in order |
| `TEMPLATES/` | Blank checkpoint and project pointer |
| `CHECKPOINTS/CURRENT.md` | Where work stopped |
| `EXAMPLES/xrpl-sentinel.md` | Pointer to the finished Sentinel desk |

## Two accounts

One repo. Add the other GitHub login as a collaborator with **Write**. Both accounts push here. Tokens stay separate; the files stay one copy.
