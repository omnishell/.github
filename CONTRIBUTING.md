# Contributing

Thanks for your interest in contributing to `omnishell` and the [Omni framework](https://github.com/omnishell/omni).

## Before You Start

- Search existing issues and pull requests to avoid duplicate work.
- For significant changes, open an issue first to discuss the design.
- Report security vulnerabilities privately as described in [SECURITY.md](SECURITY.md), never in public issues.

## Development

Omni projects are focused on Bash and `awk` with minimal dependencies.

1. Fork the relevant repository and create a feature branch.
2. Keep changes consistent with the repository's existing structure and naming.
3. Prefer built-in shell tools and `awk` over adding new dependencies.
4. Validate shell changes with:

```bash
bash -n init
bash -n mods/helper
```

Adjust paths for the repository you are changing.

## Documentation

- Keep each project `README.md` simple: ASCII art, `# About`, `# Install`, `# Basic Usage`, and `# Docs`.
- Move detailed documentation into `docs/` files.
- Start documentation with `` `<project>` is ... `` and link mentions of the Omni framework to the `omni` repository.
- Update docs and help output together with behavior changes.

## Commits and Pull Requests

- Use clear, focused commits such as `feat:`, `fix:`, `ref:`, or `doc:`.
- Keep each pull request limited to one logical change.
- Explain what changed, why it changed, and how it was tested.
- Make sure the pull request template checklist is complete.

## Branch Protection

The `main` branch is protected. Contributors must create changes on a branch outside `main` and open a pull request. Pull requests require at least one approving review from a code owner before merging.

## Code of Conduct

All participants are expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).
