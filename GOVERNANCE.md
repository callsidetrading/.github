# Governance

Callside maintains these repositories and decides what goes into them and when it's released.

The contracts and the SDK are developed in Callside's private source repository and published here. Outside proposals
are discussed in public issues and pull requests, and larger changes start as an issue. We weigh them on correctness, on
what they mean for the people whose accounts are affected, and on the cost of keeping them. Accepted changes are applied
in the private source and published with the next update, as the [contribution guide](CONTRIBUTING.md) explains.

Versions follow semantic versioning and are recorded in each repository's changelog. No version has been released yet.

## Contracts

The code of a deployed contract can't be changed. A new version is a new contract, and account owners choose whether to
move to it.

Some settings can change: the tokens and pools that can be traded, the price sources, the price band, the trading fee
and how much an account may hold and still buy. One curator proposes a change onchain and a different curator applies
it after a waiting time. The code requires at least three curators. A change to the waiting time must keep it between
one and 14 days, but a deployment can start with a shorter one, and the testnet deployment has none. The code caps the
trading fee at 0.30% and the base price band at 5%, before allowances for price feed updates and pool fees. The guardian
or any curator can halt trading at once. Resuming takes two curators and the same waiting time.

The contracts' administrator alone can change the market calendar, the bond for listing an agent and where Callside's
share of the fees goes. Verifying an agent takes an attestation from a separate reviewer and the administrator's
approval. No reviewer has been appointed, so verification is closed.

Callside holds every curator, guardian and administrator key today.
