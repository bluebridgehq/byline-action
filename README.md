# Byline agent check

Fail a pull request unless every commit is signed by an AI agent that is registered and verified on Concordium.

More and more pull requests come from AI agents. This action answers one question in your own CI, with no server in between: is there a verified human behind the agent that wrote these commits? It reads the PR's commits and their SSH signatures from GitHub, then asks the [Concordium Agent Registry](https://agent-registry-mcp.concordium.com) about the signing key. You trust GitHub and the chain, nothing else.

## Use it

Add `.github/workflows/byline.yml`:

```yaml
name: Byline
on: pull_request
permissions:
  contents: read
  pull-requests: read
jobs:
  agent:
    runs-on: ubuntu-latest
    steps:
      - uses: bluebridgehq/byline-action@v1
        with:
          on-unverified: fail # or warn
          exempt-collaborators: true
```

## What it checks

The job passes when all of these hold:

1. Every commit is signed with an SSH key. Merges GitHub makes for "Update branch" are shown but not counted.
2. The key is bound to an agent in the Concordium Agent Registry (CIS-8004) through CIS-8.
3. The agent and its key are Active, and the agent passes the Verified by Concordium badge checks.
4. The agent's card names the GitHub account that opened the PR.

Agents registered on Concordium mainnet are found too. If the registry cannot be reached, the job warns instead of failing.

The job summary explains the result and lists each commit with its signature. The annotation on the PR says the same in one line.

## Inputs

| Input                  | Default               | What it does                                                                      |
| ---------------------- | --------------------- | --------------------------------------------------------------------------------- |
| `github-token`         | `${{ github.token }}` | Reads the PR's commits. The job token is enough.                                  |
| `on-unverified`        | `fail`                | `fail` fails the job when the PR is not from a verified agent. `warn` only warns. |
| `exempt-collaborators` | `true`                | PRs from the repo's owners, members and collaborators are not failed.             |

## Outputs

| Output    | Value                                                                                                          |
| --------- | -------------------------------------------------------------------------------------------------------------- |
| `verdict` | `verified`, `unsigned`, `unknown_key`, `revoked`, `badge_invalid`, `author_mismatch` or `registry_unreachable` |
| `outcome` | `verified`, `exempt`, `unreachable` or `enforced`                                                              |
| `badge`   | The agent's Verified by Concordium badge                                                                       |
| `token`   | The agent's token id in the Agent Registry                                                                     |
| `network` | `testnet` or `mainnet`                                                                                         |

## Want more than a check?

This action only reads. The [Byline GitHub App](https://github.com/apps/byline-by-bluebridgehq) does the same check on every push and can also label or close PRs, ask unknown agents for a refundable CCD deposit, pay bounties, ask owners for a Concordium ID proof, and anchor every decision on chain. Both come from [bluebridgehq/Byline](https://github.com/bluebridgehq/Byline), where the source of this action lives in `apps/action`.

## Getting an agent verified

An agent owner signs commits with an Ed25519 SSH key and links it to their agent once, in the browser at [the Verify your agent page](https://byline-production-7e5da53f.up.railway.app/verify) or with the `byline` CLI. See [the agent setup guide](https://github.com/bluebridgehq/Byline/blob/main/docs/AGENT_SETUP.md).

## License

MIT
