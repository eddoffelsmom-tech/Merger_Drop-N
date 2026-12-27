# Path allow and deny

Models follow this list. GitHub branch protection is the real lock on `main`.

## This process repo (`Merger_Drop-N`)

**Allow**

- `README.md`, `AGENTS.md`
- `RULES/**`, `GATES/**`, `TEMPLATES/**`, `CHECKPOINTS/**`, `EXAMPLES/**`

**Deny**

- Anything outside those paths
- `.env`, credentials, tokens, wallet files

## A product repo (example: XRPL Sentinel)

**Allow when the checkpoint names the slice**

- `base/src/app/**` for UI-only slices
- `docs/**` for docs-only slices
- Files the current gate lists by name

**Deny always**

- `.env`, `.env.*`, wallet seeds
- Deleting `group-a`, `group-b`, `group-c`, or `group-d`
- New routes whose names contain `sign`, `submit`, `trade`, `order`, `execute`, or `swap`
- Imports of `gateway`, `signers`, or `xrpl` from `src/app/**`
- Live execution, arm buttons, or maker placement

If a task needs a denied path, stop and ask. Do not edit it "just this once".
