# agentprobe-check-action

GitHub Action that probes your seller URL for agentic commerce readiness and fails CI if the score drops below your threshold.

## Usage

```yaml
- uses: unitedideas/agentprobe-check-action@v1
  with:
    url: bringyour.ai
    min-grade: AGENT_READY   # or use min-score: 70
```

### Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `url` | Yes | — | Seller URL to probe |
| `min-score` | No | `70` | Minimum score (0-95). Used when `min-grade` is not set. |
| `min-grade` | No | — | Minimum grade: `NOT_READY` \| `PARTIAL` \| `AGENT_READY` \| `CERTIFIED` |

### Outputs

| Output | Description |
|--------|-------------|
| `score` | Probe score (0-95) |
| `grade` | `NOT_READY` / `PARTIAL` / `AGENT_READY` / `CERTIFIED` |
| `max-score` | Maximum possible score (95) |
| `report-url` | URL to full probe JSON report |

## Grades

| Grade | Score | Meaning |
|-------|-------|---------|
| `CERTIFIED` | ≥85/95 | Fully agent-legible — agents can discover, quote, and purchase autonomously |
| `AGENT_READY` | 70-84 | Agents can transact with guidance |
| `PARTIAL` | 40-69 | Discoverable but not transactable |
| `NOT_READY` | <40 | Opaque to agents |

## Probes

10 checks: llms.txt · OpenAPI · ai-plugin.json · MCP endpoint · commerce.json · catalog API · quote API · checkout API · payment rail declarations · refund/contact metadata

## Example workflow

```yaml
name: Agentic Commerce Check
on: [push, pull_request]

jobs:
  agentprobe:
    runs-on: ubuntu-latest
    steps:
      - uses: unitedideas/agentprobe-check-action@v1
        with:
          url: ${{ vars.SELLER_URL }}
          min-grade: AGENT_READY
```

Powered by [agentprobe.fly.dev](https://agentprobe.fly.dev) — built by [8BitConcepts](https://8bitconcepts.com).
