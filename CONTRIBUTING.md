# Contributing to ffuf-GUI

Thanks for your interest in improving ffuf-GUI! Contributions of all kinds are welcome —
bug reports, feature ideas, documentation fixes, and pull requests.

## Ways to contribute

- **Report bugs** using the issue tracker. Include steps to reproduce, expected vs. actual
  behavior, and your environment (browser, OS, version).
- **Suggest features** by opening an issue describing the use case and proposed behavior.
- **Improve docs** — typos, clarifications, and examples are always appreciated.
- **Send pull requests** for fixes and small features.

## Development setup

1. Fork the repository and clone your fork.
2. Create a branch: `git checkout -b feature/your-change`.
3. Follow the setup steps in the project [README](README.md).
4. Make your change and test it locally in a browser.

## Pull request process

1. Keep changes focused; one logical change per pull request.
2. Update documentation (including the README) when behavior changes.
3. Describe **what** changed and **why** in the pull request body.
4. Make sure the page still loads and a fuzz run completes before opening the PR.
5. Link any related issues (e.g. `Closes #12`).

## Commit messages

Use clear, imperative commit messages, for example:

```
fix: handle empty server response
feat: add export to CSV
docs: clarify installation steps
```

## Code style

Match the existing style of the project. Avoid unrelated reformatting so reviews stay small.

## Reporting security issues

Please do **not** open public issues for security vulnerabilities. See [SECURITY.md](SECURITY.md).

## Code of Conduct

By participating, you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).
