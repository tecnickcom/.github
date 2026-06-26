# Contributing to Tecnick.com LTD open-source projects

Thank you for your interest in contributing. These are the default contribution guidelines for
all of Tecnick.com LTD's open-source repositories. Individual projects may add their own
`CONTRIBUTING.md` with language- and build-specific details; when present, that file takes
precedence.

Contributions of all kinds are welcome: bug reports, bug fixes, documentation, new features,
and refactors.

---

## Code of conduct

All participation is governed by our [Code of Conduct](CODE_OF_CONDUCT.md). By taking part you
agree to abide by it. Report unacceptable behaviour to [info@tecnick.com](mailto:info@tecnick.com).

## Security issues

Do not open a public issue for security vulnerabilities. Follow the [Security Policy](SECURITY.md)
and report them privately.

---

## Reporting a bug

1. Check whether it is a security issue; if so, follow the Security Policy instead.
2. Search the project's existing issues to avoid duplicates.
3. Open a new issue with:
   - a clear title and description,
   - the project version and your environment (language runtime, OS),
   - a minimal, self-contained reproduction (a short script or failing test is ideal),
   - expected versus actual behaviour, and any relevant error output.

The more precise and reproducible the report, the faster it can be triaged.

## Proposing a feature

Open an issue describing the use case and proposed interface before writing code, so the
direction can be agreed first. Once accepted, follow the pull-request workflow below.

## Submitting a pull request

1. Fork the repository and create a branch from `main`
   (`fix/short-description` or `feature/short-description`).
2. Make your change, following the project's coding standards (see its README).
3. Add or update tests to cover the change.
4. Run the project's quality checks locally and make sure they pass (each project documents how,
   for example `make qa`).
5. Open a pull request against `main`, describe the problem and solution, and reference the
   related issue (for example `Fixes #123`).

Keep pull requests focused (one fix or feature each), and do not bump version numbers; releases
are handled by the maintainer.

## Commit messages

Use concise, imperative-mood messages with a type prefix:

```
fix: correct path traversal in the loader
feat: add support for X
test: add regression test for #123
docs: update contributing workflow
refactor: extract helper
chore: update dependencies
```

---

## Questions

For anything not covered here, open a discussion or issue on the relevant repository, or contact
[info@tecnick.com](mailto:info@tecnick.com).
