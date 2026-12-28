# Development

Keep each tool self-contained under `tools/<slug>/` with its own README, license and dependencies. Keep credentials out of Git.

- Bots: in the tool directory, run `npm ci` and `npm test`. Use a local test configuration for `npm run check`. Build Docker images with that directory as the build context.
- Apps Script: run `node --check < code.gs` in a POSIX shell from the tool directory. This checks syntax only. Test triggers and service integrations in a private Apps Script project.

Each tool has a path-filtered workflow under `.github/workflows/`. Copy the matching entry point for new tools and adjust its paths and input. Changes to a shared workflow run checks for every tool that uses it.
