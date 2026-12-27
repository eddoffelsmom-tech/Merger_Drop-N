# Safety invariants

- Never add or expose credentials, wallet seeds, private keys, tokens, or environment files.
- Never implement live trading, signing, order submission, or execution.
- Never add arm controls or maker placement.
- Keep product changes UI-only or docs-only unless the current gate names a specific code path.
- Keep deletion, route, and import restrictions from `path-allowdeny.md`.
- Stop immediately when authorization fails; do not retry by changing accounts or bypassing controls.
