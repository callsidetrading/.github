# Governance

Callside maintains these repositories and decides what goes into them and when it's released.

The contracts and the SDK are developed in Callside's private source repository and published here. Outside proposals
are discussed in public issues and pull requests, and larger changes start as an issue. We weigh them on correctness, on
what they mean for the people whose accounts are affected, and on the cost of keeping them. Accepted changes are applied
in the private source and published with the next update, as the [contribution guide](CONTRIBUTING.md) explains.

Versions follow semantic versioning and are recorded in each repository's changelog.

## Robinhood Chain mainnet

The [deployment record](https://github.com/callsidetrading/contracts/blob/main/deployments/4663.json) identifies the
direct trading contracts deployed on chain 4663 on 23 December 2026.

The code of a deployed contract can't be changed. A new version is a new contract, and account owners choose whether to
move to it.

Callside holds every curator, guardian and administrator key today. The administrator is a Safe requiring two
of three signatures. All three signers are under the same operator's control. No outside party has to agree.

Curators set the approved tokens and pools, price sources, price bands, trading fee and account cap. After a one-time
setup by the deployer, one curator proposes a change and another applies it after the waiting period. The registry
requires at least three curators. The initial delay on mainnet is 24 hours. The initial trading fee is 0.10% and
the account cap for buys is $25,000. The fee can rise to 0.30% for existing accounts without another signature from
their owners. The base price band can reach 5% before allowances for feed updates and pool fees.

The guardian or any curator can halt a token or all trading immediately. Both a halt and a delisting prevent owners
and agents from selling affected tokens through Callside. Withdrawals depend on account access, network availability
and issuer restrictions. Resuming trading takes two curators and the full waiting period.

The contracts' administrator alone can change the market calendar, the bond for listing an agent and where Callside's
share of the fees goes. Verification requires a reviewer. The mainnet registry permanently sets its reviewer
to the zero address. Verification, following and live trials require a different deployment.

Mainnet listings require a nonzero bond. The initial bond is zero, so new listings are closed.
Registration itself remains open, and a builder can register multiple agents or use several accounts.
Neither the declared model nor a prompt fingerprint proves what ran. Check the other
registrations from the same account and the [scoring rules](https://callsidetrading.com/guide/scoring/).
