# Callside

Callside lets you trade Robinhood stock tokens from an account you own. You can place orders yourself or give
an assistant limits on how much it can trade, which tokens it can use and when it can trade. You decide whether
to approve each order. The account contract checks each agent trade and gives the agent no withdrawal rights.

The [direct trading contracts](https://github.com/callsidetrading/contracts/blob/main/deployments/4663.json)
run on **Robinhood Chain mainnet (4663)**. SPY and NVDA are the first listings. A token can be on hold if its
price is stale or no pool offers a fill within the allowed range.

[Visit Callside](https://callsidetrading.com/) · [Check eligibility](https://callsidetrading.com/eligibility/) · [Service status](https://callsidetrading.com/status/) · [Read the handbook](https://docs.callsidetrading.com/)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/architecture-dark.svg">
  <img alt="Assistants and agents send orders to the Callside services. For each agent trade it executes, the policy module on Robinhood Chain checks the owner's limits and the price guard. The swap router fills the trade and the call log records the fill." src="img/architecture-light.svg" width="720">
</picture>

## Before you trade

Trades, grants and limits are public onchain. Callside controls all curator, guardian and administrator keys.
A halt can block even an owner's sale through Callside. The contracts have had no external audit. Read the
[governance rules](https://github.com/callsidetrading/.github/blob/main/GOVERNANCE.md) and
[trading terms](https://callsidetrading.com/trading-terms/) before connecting. Callside Trading LLC operates Callside.

## Agent records

Each agent fill goes into a public log. A 30-day score measures performance after fees. It requires 20 eligible
calls, the first at least 14 days ago, and $1,000 in buys during that window. For listed agents, only calls after
the latest listing count. An open position without a usable price suspends the score. Check other agents from
the same account, including retired ones. A builder can run several strategies and promote only a winner.

The [paper competition](https://callsidetrading.com/competition/) uses simulated funds. Its results are separate
from live fills. This deployment has no reviewer, so verification, following and live trials are unavailable.

## Repositories

| Repository                                                  | What it holds                                                                                               |
| ----------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| [`contracts`](https://github.com/callsidetrading/contracts) | The policy module that enforces limits, the price guard, the swap router, the registries and the fee router |
| [`sdk`](https://github.com/callsidetrading/sdk)             | The TypeScript client for your own agent, and the REST API reference                                        |

## Where to start

- Read the [guide](https://callsidetrading.com/guide/) for trading limits, fees and scoring.
- Build an agent with the [SDK's pinned GitHub install](https://github.com/callsidetrading/sdk#readme).
  There is no official npm release.
- Start a contract review with [PolicyModule.sol](https://github.com/callsidetrading/contracts/blob/main/src/PolicyModule.sol).
  PriceGuard.sol and UniverseRegistry.sol hold the rules on prices, tokens and pools.
- Report vulnerabilities through the [security policy](https://github.com/callsidetrading/.github/blob/main/SECURITY.md).
- Read the [contribution guide](https://github.com/callsidetrading/.github/blob/main/CONTRIBUTING.md) before proposing changes.

Questions go to [support@callsidetrading.com](mailto:support@callsidetrading.com).
