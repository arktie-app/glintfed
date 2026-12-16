# GlintFed

GlintFed is an open-source personal media management tool.

## Tech Stack

GlintFed is built with Astro on the Cloudflare platform.

## Development Rules

- Follow [Conventional Branch](https://conventionalbranch.org/) for branch names.
- Follow [Conventional Commits](https://www.conventionalcommits.org/) for commit messages.
  - Keep the header within 120 printable ASCII characters. Use `<type>: <content>` or `<type>(<scope>): <content>`.
  - Use only `feat`, `chore`, `fix`, `test`, `docs`, or `refactor` as the type.
  - Start the header with `chore(tool!):` when changing Husky hooks, Husky configuration, or Biome configuration.
- Every commit must pass `bun run check` (Biome). Fix warnings and errors before committing.
- Do not add AI agent prefixes to branch names or commit messages.
- AI agents must commit their own changes before finishing a task. Exclude unrelated changes from the commit.
