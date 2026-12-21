# Contributing

Bug reports, fixes and documentation improvements are welcome.

## Before you start

- For a small fix, open a pull request.
- For a new feature, or a change to how a contract behaves, open an issue first. Deployed contracts can't be changed, so
  some ideas only fit a later version.
- For a vulnerability, follow the [security policy](SECURITY.md) instead.

## Pull requests

1. Fork the repository and branch from `main`.
2. Follow the repository's README to install and run the checks.
3. Add a test that fails without your change.
4. Keep one subject per pull request, and describe what changes for the people who use it.

The checks have to pass before a change is merged. Pull requests are squashed into one commit, and your authorship is kept.

## Style

The formatter settles layout: Biome for TypeScript and `forge fmt` for Solidity. Comments explain why something is done,
where the code can't. Commit messages are short and start with a verb.

By contributing you agree that your work is published under the license of the repository it goes into, and that you follow
the [code of conduct](CODE_OF_CONDUCT.md).
