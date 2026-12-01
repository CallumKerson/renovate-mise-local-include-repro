# Renovate: mise local includes and their lock file

A minimal reproduction for Renovate's mise manager.

- `mise.toml` includes a local file: `include = ["tools/shared.toml"]`.
- `tools/shared.toml` declares `jq = "1.7.1"`.
- mise locks the included tools in the including config's lock file, so
  `mise.lock` (beside `mise.toml`) pins jq 1.7.1. `tools/` has no lock file.
- `renovate.json` adds `tools/*.toml` to the mise manager's
  `managerFilePatterns`, since Renovate doesn't follow local includes.
- CI runs `mise install --locked`.

Expected: Renovate's jq update changes `tools/shared.toml` and refreshes
`mise.lock`. Actual: it changes only `tools/shared.toml`, so the locked install
fails on its pull request with `jq@<new> is not in the lockfile`.
