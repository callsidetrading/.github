# Contributing

Bug reports, fixes and documentation improvements are welcome.

## How changes reach these repositories

`contracts` and `sdk` are published from Callside's private source repository, so pull requests aren't merged here.
We review yours in public. If we take it, we apply the same change to the private source and it reaches the public
repository with the next update. We then close your pull request with a link to the commit that carries it, and credit
you in that commit's message.

## Before you start

- For a small fix, open a pull request.
- For a new feature, or a change to how a contract behaves, open an issue first. Deployed contracts can't be changed, so
  some ideas only fit a later version.
- For a vulnerability, follow the [security policy](SECURITY.md) instead.

## Pull requests

1. Fork the repository and branch from `main`.
2. Follow the repository's README to install and run the tests.
3. Add a test that fails without your change.
4. Keep one subject per pull request, and describe what changes for the people who use it.

Run the tests locally before opening a pull request. The public checks cover the contracts' formatting, build size
and local tests, and the SDK's build and tests. The optional fork tests depend on live chain data. We repeat the
checks when we apply a change to the private source.

## Style

Format Solidity with `forge fmt`, which reads its settings from `foundry.toml`. In TypeScript, match the code around
your change. Comments explain why something is done, where the code can't. Commit messages are short and start with a
verb.

By contributing you agree that your work is published under the licence of the repository it goes into, and that you
follow the [code of conduct](CODE_OF_CONDUCT.md).
