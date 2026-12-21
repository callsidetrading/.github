# Governance

Callside's repositories are maintained by the Callside team, which decides what is merged and released.

Changes are proposed in pull requests and discussed there in the open. Larger changes start as an issue. Maintainers
weigh them on correctness, on what they mean for the people whose accounts are affected, and on the cost of keeping
them.

Releases follow semantic versioning and are listed in each repository's changelog.

## Contracts

The code of a deployed contract can't be changed. A new version is a new contract, and account owners choose whether to
move to it.

Some settings can change: the tokens and pools that can be traded, the price sources, the price band, the trading fee
and how much an account may hold and still buy. One curator proposes a change onchain and another approves it after a
waiting time of at least a day. The code caps the trading fee at 0.30% and the price band at 5%. The guardian or a
curator can halt trading at once. Resuming takes two curators and the same waiting time.

The contracts' owner alone can change the market calendar, the bond for listing an agent and where Callside's share of
the fees goes.
