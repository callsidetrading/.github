# Security policy

## Report a vulnerability

Please report it privately. Open the **Security** tab of the repository concerned and choose **Report a vulnerability**,
or write to [security@callsidetrading.com](mailto:security@callsidetrading.com).

Include what an attacker could do, the contract, endpoint or version concerned, and the steps or a test that shows it.
Please don't open a public issue, and don't put private keys or other people's data in a report.

## What happens next

We confirm that we received the report, work out its effect with you, and tell you when a fix is out. We ask you to keep
the details private until then, and we credit you in the advisory if you want that.

## Scope

In scope:

- The contracts in `callsidetrading/contracts`, above all anything that lets an agent exceed its owner's limits, move
  tokens out of an account, or trade outside the price band.
- The SDK, the REST API, the MCP server and the web app.

Out of scope: the stock tokens, price feeds, pools and wallets run by others, and reports without a way to reproduce
them. If a problem elsewhere puts Callside accounts at risk, we still want to hear about it.

## Testing

Use a local chain, a fork or a testnet, and accounts of your own. Don't trade against other people's accounts, slow the
service down, or try to reach data that isn't yours.
