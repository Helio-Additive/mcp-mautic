---
name: repo
description: Apply Helio Additive's language and Devbox rules when choosing a language for code or scripts, or creating, changing, or reviewing a repository.
---

# Helio repositories

- Use Rust for all code that works directly with customers.
- Use TypeScript for tooling, scripts, CI helpers, test harnesses, codegen, and
  migration helpers. Always use `bun` / `bunx` (`bun install`, `bun run`, `bunx ...`);
  never `npm`, `npx`, `pnpm`, `yarn`, `node`, or `tsx`.
- Use Python only for work available solely in its ecosystem, such as ML;
  convenience does not qualify.

- Keep both `devbox.json` and `devbox.lock` at the repository root and commit both
  to Git. Do not ignore the lockfile.
- Pin every package in `devbox.json` to a specific, exact version. Use
  `"go@1.23.4"`, for example. Never use `latest`, a bare package name, a version
  range, or a floating major/minor version. Apply the same requirement to package
  entries written in object form.
- Choose exact versions compatible with the repository. The versions below
  illustrate pin syntax; they are not prescribed versions for every project.

```json
{
  "packages": [
    "go@1.23.4",
    "just@1.40.0"
  ]
}
```

- When adding or changing a package, use Devbox to resolve the exact version and
  regenerate `devbox.lock`. Do not fabricate or hand-edit lockfile entries.
- Review and commit `devbox.json` and `devbox.lock` together when dependencies
  change. Confirm the development environment resolves with Devbox before
  declaring the configuration ready.
