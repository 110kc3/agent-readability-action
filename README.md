# Agent Readability Score

A GitHub Action that grades a deployed website against a published
agent-readability checklist (llms.txt, robots.txt rules for AI crawlers, sitemap,
schema.org JSON-LD, Open Graph, agent cards, MCP server cards and more), writes a
step summary with a fix guide for every failing check, and can fail the workflow
below a score threshold.

It calls the free score API of [AI Product Index](https://index.percall.dev). No
account, token or payment is needed.

## Usage

```yaml
name: agent-readability
on:
  pull_request:
  push:
    branches: [main]

jobs:
  score:
    runs-on: ubuntu-latest
    steps:
      - id: grade
        uses: 110kc3/agent-readability-action@v1
        with:
          url: https://your-site.example
          min-score: 55
      - run: echo "Scored ${{ steps.grade.outputs.score }} (${{ steps.grade.outputs.letter }})"
```

Point `url` at a deployed page: production, or a preview URL from an earlier
deployment step. The service fetches that URL over the internet; it cannot see
files in the pull request.

## Inputs

| Input | Default | Meaning |
|---|---|---|
| `url` | required | Absolute http(s) URL to score. |
| `min-score` | `0` | Fail when the score is below this whole number; `0` never fails on the score. |
| `check-set` | `v2` | `v2` scores 20 checks, `v1` the original 13. |
| `fail-on-service-error` | `false` | Fail instead of warning when the service is rate limited, unreachable or answers 5xx. |
| `api-base` | `https://index.percall.dev` | Scoring service; must be https. |

## Outputs

| Output | Meaning |
|---|---|
| `score` | Numeric score out of 100. |
| `letter` | Letter grade A-F. |
| `passed` | Number of passing checks. |
| `total-checks` | Number of scored checks. |
| `score-url` | The score API request that produced the result. |

## Behaviour

- An unreachable target or an invalid URL fails the step.
- A rate limit (60 new audits per IP per hour), network error or 5xx from the
  scoring service only warns by default, so an outage of the service does not
  block your pull request.
- Results are cached by the service for up to an hour per URL and check set, so a
  re-run straight after a deployment can report the previous grade.
- The score measures technical checklist coverage. It does not measure AI
  visibility, referrals or successful agent tasks.

Each failing check links to its guide in the
[checklist](https://index.percall.dev/checks/).

## Development

Requires Node 22 or newer; the action itself runs on the `node24` runner and has
no dependencies.

```bash
node --test score-check.test.mjs
```

`score-check.mjs` holds the logic; `main.mjs` only reads inputs from the
environment, writes `GITHUB_OUTPUT` and `GITHUB_STEP_SUMMARY`, and sets the exit
code.

## License

MIT
