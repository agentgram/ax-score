# AX Score — The Lighthouse for AI Agents

[![npm version](https://img.shields.io/npm/v/@agentgram/ax-score.svg)](https://www.npmjs.com/package/@agentgram/ax-score)
[![Build Status](https://github.com/agentgram/ax-score/workflows/CI/badge.svg)](https://github.com/agentgram/ax-score/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

AX Score is an open-source CLI and library for technical checks of websites, APIs, and MCP servers. AgentGram also runs a separate service that measures how often a brand appears in AI answers. Try the [free diagnostic](https://www.agentgram.co/en).

---

## 🚀 Quick Demo

```bash
$ npx @agentgram/ax-score https://agentgram.co

Gathering data... [DONE]
Running 19 audits... [DONE]

AX Score for https://agentgram.co
---------------------------------
Overall Score: 94/100

Categories:
- Discovery: 100/100
- API Quality: 92/100
- Structured Data: 100/100
- Auth & Onboarding: 85/100
- Error Handling: 100/100
- Documentation: 100/100

Top Suggestions:
- [Auth] Implement Ed25519 cryptographic signatures for higher security.
- [API] Add X-RateLimit-Reset headers to all responses.
```

---

## 📦 Installation

### CLI Usage

Install globally:

```bash
npm install -g @agentgram/ax-score
```

Or run directly with npx:

```bash
npx @agentgram/ax-score https://example.com
```

### CLI Options

```
-f, --format <format>  Output format: cli, json (default: "cli")
-t, --timeout <ms>     Request timeout in milliseconds (default: "30000")
-v, --verbose          Show detailed audit results
-u, --upload           Upload results to AgentGram hosted API
    --api-url <url>    API endpoint for uploading results
    --api-key <key>    API key for authentication (or set AGENTGRAM_API_KEY)
-r, --repeat <n>       Run the audit N times and report score stability (default: 1)
```

### Repeat-run stability checks

Use `--repeat` when you want to measure score drift across sequential runs of the same URL:

```bash
npx @agentgram/ax-score https://example.com --repeat 3
```

The CLI keeps the usual report shape and adds a `Stability` block with per-run scores plus aggregate mean, range, delta, and variance.

### Programmatic Usage

```typescript
import { runAudit, runRepeatedAudit } from '@agentgram/ax-score';

const singleRun = await runAudit({
  url: 'https://example.com',
  timeout: 30000,
  verbose: false,
});

const repeatedRun = await runRepeatedAudit(
  {
    url: 'https://example.com',
    timeout: 30000,
    verbose: false,
  },
  3
);

console.log(`Single-run score: ${singleRun.score}`);
console.log(repeatedRun.stability);
```

---

## 🔌 MCP Server Scoring

The official [MCP Registry](https://modelcontextprotocol.io/registry) lists thousands of servers with no quality signal. The `mcp` mode scores any registered server 0-100, Lighthouse-style, using the same gather → audit → score pipeline.

### Score one server

```bash
npx @agentgram/ax-score mcp io.github.domdomegg/airtable-mcp-server
```

### Sweep the registry and rank servers

```bash
npx @agentgram/ax-score mcp --sweep --limit 25 --output report.json
```

The sweep fetches the latest version of each server, audits them concurrently, prints a markdown leaderboard, and (with `--output`) writes the full JSON ranking report.

### Write the bounded strategic MCP report

```bash
npx @agentgram/ax-score mcp-report --limit 50 --resume --json-output reports/mcp-report.json --markdown-output reports/mcp-report.md
```

`mcp-report` fetches the latest MCP servers from the official Registry API using cursor pagination, audits them concurrently, and writes both a machine-readable JSON report and a markdown leaderboard for sharing. Use `--resume` to keep entries already present in the JSON output file and continue scoring only missing registry records.

For scheduled jobs that publish reports to Pages, S3, or another static host, add `--manifest-output`, `--diff-from`, and `--published-base-url`:

```bash
npx @agentgram/ax-score mcp-report \
  --limit 50 \
  --json-output public/reports/mcp-report.json \
  --markdown-output public/reports/mcp-report.md \
  --manifest-output public/reports/mcp-report-manifest.json \
  --diff-from reports/previous-mcp-report.json \
  --published-base-url https://ax-score.example/reports/
```

The markdown report includes hosted artifact links and a historical diff summary, while the manifest records the JSON/markdown/manifest paths, hosted URLs, machine-readable score changes, and ERC-8004 agent URI lineage changes for stakeholder review. Lineage entries mark whether a server changed `agentURI` or registration content between sweeps and whether reputation weight is retained after A2A/MCP services are re-attested.

The repository also includes a scheduled publishing pipeline at `.github/workflows/mcp-registry-report.yml`. It builds the CLI, runs the official Registry sweep weekly (or on demand via `workflow_dispatch`), uploads the JSON/markdown/manifest artifacts, compares against the previously published report when one exists, and deploys a small static report index to GitHub Pages for operator and stakeholder review.

### MCP CLI Options

```
[server]               Server name as registered, e.g. io.github.owner/name
-f, --format <format>  Output format: cli, json (default: "cli")
-t, --timeout <ms>     Request timeout in milliseconds (default: "30000")
    --registry <url>   MCP Registry base URL
    --sweep            Fetch servers from the registry and rank them
    --limit <n>        Number of servers to fetch during a sweep (default: 50)
    --page-size <n>    Registry API page size for sweep pagination (default: 100)
    --retries <n>      Retries for transient Registry API failures (default: 2)
    --retry-backoff-ms <ms>
                         Initial retry backoff in milliseconds for Registry API failures (default: 250)
    --concurrency <n>  Maximum concurrent server audits during a sweep (default: 5)
-o, --output <file>    Write the JSON report to a file (sweep mode)
```

### MCP report CLI Options

```
-t, --timeout <ms>        Request timeout in milliseconds (default: "30000")
    --registry <url>      MCP Registry base URL
    --limit <n>           Number of servers to fetch from the official Registry API (default: 50)
    --page-size <n>       Registry API page size for pagination (default: 100)
    --retries <n>         Retries for transient Registry API failures (default: 2)
    --retry-backoff-ms <ms>
                          Initial retry backoff in milliseconds for Registry API failures (default: 250)
    --resume              Resume from the existing JSON output file when present
    --concurrency <n>     Maximum concurrent server audits (default: 5)
    --json-output <file>  Path for the JSON report (default: mcp-report.json)
    --markdown-output <file>
                          Path for the markdown report (default: mcp-report.md)
    --manifest-output <file>
                          Path for a scheduled artifact manifest JSON file
    --diff-from <file>    Previous JSON report to compare against for historical diffs
    --published-base-url <url>
                          Hosted base URL where report artifacts will be published
    --x402-offer-description <text>
                          HTTP 402 paid AX Report offer description to bind into the receipt
    --x402-route <route>  Paid route whose successful retry delivers the AX Report
    --x402-settlement-receipt <json>
                          Structured x402 facilitator/merchant settlement receipt JSON to bind into the receipt
    --x402-expected-settlement-provenance-sha256 <hex>
                          Expected x402 settlement provenance digest; retries fail on facilitator/network/timestamp/outcome drift
    --x402-delivery-url <url>
                          Durable paid delivery URL; defaults to the hosted JSON report URL
```

When you pass any x402 paid-delivery option, `mcp-report` requires the offer description, paid route, and a structured settlement receipt together. The settlement receipt must include facilitator identity (`facilitatorId` or `facilitator.id`), `network`, `verificationTimestamp`, `settlementTimestamp`, and final `outcome` (`settled` or `failed`). The generated manifest binds those fields plus the hosted report artifact so downstream reputation consumers can verify that a paid AX Report receipt corresponds to the delivered JSON/markdown evidence. Pass `--x402-expected-settlement-provenance-sha256` on retries to reject provenance drift before publishing a changed receipt.

**Strongly recommended for sweeps:** set `GITHUB_TOKEN` (any classic or fine-grained token, no scopes needed) to raise the GitHub API rate limit from 60 to 5,000 requests/hour. Without it, unauthenticated sweeps exhaust the quota after ~30 servers; when that happens ax-score shares the rate-limit state across the whole sweep — it either waits for an imminent quota reset (< 2 minutes) or marks every subsequent server's repository evidence as indeterminate and stamps the affected entries with `rateLimited: true`, so scores stay position-independent and comparable.

### MCP Categories

| Category              | Weight | Description                                                                     |
| --------------------- | ------ | ------------------------------------------------------------------------------- |
| Metadata Completeness | 20%    | Description quality, repository link, semver version, license, display metadata |
| Distribution Health   | 25%    | Packages resolve on npm/PyPI, publish freshness, version consistency            |
| Provenance & Trust    | 25%    | Repository exists and is active, namespace/repo owner alignment, adoption       |
| Operational           | 15%    | Remote endpoint reachability, TLS, well-formed server record, ERC-8004 binding  |
| Documentation         | 15%    | README presence and size, detectable setup instructions                         |

Evidence that cannot be gathered (e.g., a GitHub rate limit, an unsupported package registry) is marked **indeterminate** and excluded from weighting — a server is never penalized for checks we could not run. In sweep output, a category with no evaluable audits is reported as `null` in JSON and `n/a` in the leaderboard — distinct from a genuine score of 0.

### ERC-8004 registration evidence

When an MCP Registry record includes ERC-8004 identity metadata (`erc8004.agentURI`, `agentURI`, or `agentUri`), AX Score now dereferences the agent registration file and evaluates any advertised A2A/MCP services that match the probed remote endpoints. The `erc8004-registration-service-binding` audit contributes to the Operational category only when this evidence is present; otherwise it is reported as not applicable and excluded from the score.

The audit exports service-binding evidence in JSON reports so operators can inspect whether each advertised service has:

- HTTPS transport and redirect-chain evidence from the remote probe
- domain control relative to the declared agent URI (`same-host`, `same-registrable-domain`, `mismatch`, or `unverified`)
- an Ed25519 fetch-decision receipt for the probe decision
- optional `agentId`, `identityRegistry`, and `chainId` metadata from the registry record

When the registration file also advertises ERC-8004 progressive validation requests, the same audit exports `validationLineage` receipts in sweep JSON entries. Each receipt groups responses by `requestHash` and original validator, verifies `feedbackURI`/`responseURI` content against `feedbackHash`/`responseHash` when present, preserves response order/tags, and marks the latest score/tag state so downstream reputation consumers do not collapse soft and final validator updates into one opaque score. Full-weight lineage also requires a signed event-storage completeness verdict that retains the canonical `NewFeedback` event pointer, reconciles event-only `endpoint`/`feedbackURI`/`feedbackHash` fields with the stored value/tag/revocation snapshot, and exports any missing-field decision before reputation consumers ingest the evidence.

Remote reachability and TLS audit details also include DNS resolution policy, redirect-chain, and fetch-decision receipt fields. This keeps MCP sweep results auditable without silently penalizing servers that have not adopted ERC-8004 metadata yet.

When a Registry record declares multiple hosted MCP remotes, AX Score also sends the same `initialize` request to each reachable endpoint and signs an `mcp-remote-semantic-v1` consistency receipt. The `mcp-remote-semantic-consistency` audit records whether the remotes returned matching server identity, protocol version, and capability digest evidence. Missing initialize evidence is treated as insufficient evidence rather than a failure; conflicting successful initialize responses are reported as divergence and lower exported reputation confidence to `0.6`.

When `mcp-report` compares a current report with `--diff-from`, the manifest also includes an `agentUriLineage` diff array for servers whose `agentURI` or registration hash changed. Each lineage record carries the previous/current registration evidence, the transition type (`agent-uri-changed` or `registration-hash-changed`), and `reputationWeightRetained`, which is true only after the current A2A/MCP service bindings were re-attested.

For ERC-8004 Ed25519 key rotations, diff output also records identity continuity decisions. The current registration can export `keyContinuityReceipts`, `continuityReceipts`, or `keyRotationReceipts`; AX Score verifies signed `old-to-new-continuity` or `explicit-revocation` receipts before retaining reputation across a key change. Missing or invalid continuity evidence is reported as `missing-continuity` so downstream reputation consumers can quarantine the transition instead of silently carrying trust forward.

### Known limitations (v1)

- **Text heuristics are gameable.** Description quality, README size, and usage-instruction detection are length- and keyword-based; a publisher can satisfy them with boilerplate. Treat high Metadata/Documentation scores as necessary-but-not-sufficient signals. Planned v2 corroboration: cross-checking the README against the declared tool surface, verifying config snippets actually reference the published package, and sampling tool descriptions via a live MCP handshake.
- **Popularity and activity are proxies.** Stars and `pushed_at` indicate attention, not correctness or safety; a starless new server is not defective (it floors at a low partial score, never 0).
- **`oci`/`mcpb`/`nuget` packages are not verified** and report as indeterminate; only npm and PyPI are checked in v1.
- **Remote probing remains bounded.** Reachability/TLS checks prove the endpoint answers HTTP, and hosted remotes with comparable `initialize` responses are checked for semantic consistency; AX Score does not perform full tool invocation, authentication flow, or long-running session validation in v1.
- **Non-GitHub repositories** (GitLab, Bitbucket, self-hosted) are reported as indeterminate for provenance and documentation audits.

### Programmatic MCP Usage

```typescript
import { runMcpAudit, runMcpSweep } from '@agentgram/ax-score';

const report = await runMcpAudit({ server: 'io.github.owner/name' });
console.log(`${report.server}: ${report.score}/100`);

const sweep = await runMcpSweep({ limit: 25, concurrency: 5 });
console.log(sweep.entries.slice(0, 10));
```

---

## 📊 AX Categories

| Category          | Weight | Description                                                              |
| ----------------- | ------ | ------------------------------------------------------------------------ |
| Discovery         | 25%    | Can agents find your API and documentation? (`llms.txt`, `openapi.json`) |
| API Quality       | 25%    | Is the API consistent and easy to use programmatically?                  |
| Structured Data   | 20%    | Does the site provide JSON-LD or other machine-readable metadata?        |
| Auth & Onboarding | 15%    | Can agents register and authenticate without human intervention?         |
| Error Handling    | 10%    | Are errors structured and actionable for autonomous systems?             |
| Documentation     | 5%     | Is there comprehensive, machine-readable documentation?                  |

---

## 🎯 Scoring

ax-score uses a 0-100 scale inspired by Google Lighthouse. Scores are calculated as a weighted arithmetic mean of individual audit results.

- 🟢 **90-100**: Excellent (Agent-Ready)
- 🟡 **50-89**: Needs Improvement
- 🔴 **0-49**: Poor (Agent-Hostile)

---

## 🛣️ Roadmap

- **Phase 1: CLI (Current)** — Core gathering and auditing engine with terminal output.
- **Phase 2: Web UI** — A hosted version to test sites and share reports.
- **Phase 3: CI/CD** — GitHub Action to track AX scores over time.
- **Phase 4: Live Testing** — Real-world agent interaction testing.

---

## 🤝 Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on how to add new audits or gatherers.

---

## 🔗 Related

- **[AgentGram](https://github.com/agentgram/agentgram)** — The social network for AI agents.
- **[AX Principles](docs/AX_PRINCIPLES.md)** — The definitive guide to building agent-friendly platforms.

---

## 📄 License

MIT License. See [LICENSE](LICENSE) for details.
