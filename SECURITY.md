# Security policy

## Report a vulnerability

Please report it privately. Open the **Security** tab of the repository concerned and choose **Report a vulnerability**,
or write to [security@callsidetrading.com](mailto:security@callsidetrading.com).

Include what an attacker could do, the contract and function or the SDK version concerned, and the steps or a test that
shows it. Please don't open a public issue, and don't put private keys or other people's data in a report.

## Scope

This policy covers the following systems.

- The contracts in [`callsidetrading/contracts`](https://github.com/callsidetrading/contracts), above all anything that
  lets an agent exceed its owner's limits, move tokens out of an account, or trade outside the price band.
- The TypeScript client in [`callsidetrading/sdk`](https://github.com/callsidetrading/sdk).
- The hosted web app, API and MCP server when open to the public.

The contracts have not had an external audit. Use the
[mainnet deployment record](https://github.com/callsidetrading/contracts/blob/main/deployments/4663.json)
to identify the affected contract on Robinhood Chain (4663).

Third-party stock tokens, price feeds, pools and wallets are outside this policy, as are reports without a way to
reproduce the problem. If a problem elsewhere puts the contracts or the people using them at risk, we still want
to hear about it.

## What happens next

We aim to confirm that we have your report within five working days. We then work out its effect with you, keep you
informed while we fix it, and tell you when the fix is out. We ask you to keep the details private until then, and we
credit you in the advisory if you want that.

A deployed contract can't be patched. Depending on the flaw, the fix can be a halt, a changed setting or a new version
that account owners move to.

There's no bug bounty, so reports aren't paid.

## Testing and safe harbour

Use a local chain, a fork or a testnet, and accounts of your own. Don't trade against other people's accounts, disrupt a
deployment that others use, or try to reach data that isn't yours.

If you act in good faith and stay within this policy, Callside Trading LLC, a Wyoming limited liability company, won't
take legal action against you for that research. This covers only Callside's own code and systems. We can't give
permission on behalf of others, such as Robinhood, the stock token issuers or the operators of pools and price feeds.
