---
name: testing
description: Apply Helio Additive testing rules whenever adding a feature, fixing a bug, or writing, moving, or changing tests in any Helio-Additive repository.
---

# Helio testing

- Every new feature requires unit tests in its repository and integration test
  updates in `Helio-Additive/tests` that define the feature's behavior.
- Every bug fix requires unit tests in its repository and integration test
  updates in `Helio-Additive/tests` that reproduce the bug and prove the fix.
- Run the repository's own test suite. Report results and blocked verification.

## Integration tests

- Run every integration test through `just test`:
  **category → suite → region → environment**, including tests prepared elsewhere
  for `Helio-Additive/tests`.
- Register all suites and test files in the runner's discovery, manifests,
  dispatch, and menus. Update registration when moving or renaming tests.
- Never add opt-in env-var gates such as `MCP_*_LIVE_TEST` or `*_DEPLOYED`
  that skip tests by default. Use only the runner's existing environment rules
  for nightly/staging versus production read-only or real calls.
- Never require a separate live `bun test --config ...` command. Reach internal
  Bun subprocesses automatically through `just test`.
- Handle shared OAuth callback ports and similar constraints inside the runner,
  using sequential execution where needed, with no extra setup.
- Before finishing, verify menu visibility and run the chosen category, suite,
  region, and environment. Confirm the new or changed tests actually execute.
  Report the selection, results, and any incomplete verification.
