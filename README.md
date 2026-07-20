<p align="center">
  <img src="./assets/banner.svg" alt="mockingbird777 — local-first developer tools" width="100%" />
</p>

<p align="center">
  <strong>Open-source tools for AI-agent security, observability, and code intelligence.</strong><br />
  Local-first · useful in sixty seconds · designed for automation
</p>

<p align="center">
  <a href="https://github.com/mockingbird777?tab=repositories">Repositories</a>
  ·
  <a href="https://github.com/mockingbird777/hooktripwire/issues">Ideas & feedback</a>
  ·
  <a href="https://github.com/mockingbird777/hooktripwire/discussions">Discussions</a>
</p>

## Start here: audit the automation your coding agent can execute

**[HookTripwire](https://github.com/mockingbird777/hooktripwire)** statically audits agent hooks, workflow files, permissions, and shell-backed automation without executing a scanned command or uploading your configuration.

```bash
npx --yes github:mockingbird777/hooktripwire .claude .cursor .github/workflows
```

[**Open the interactive security lab →**](https://mockingbird777.github.io/hooktripwire/) · [Read the threat model](https://github.com/mockingbird777/hooktripwire#security-model) · [☆ Star HookTripwire](https://github.com/mockingbird777/hooktripwire)

## Pick the tool for the question you have

| I need to… | Start with | Result |
|---|---|---|
| review AI-agent hooks before they run | [HookTripwire](https://github.com/mockingbird777/hooktripwire) | terminal, JSON, SARIF, or HTML security findings |
| explain a slow or looping agent run | [SpanGarden](https://github.com/mockingbird777/spangarden) | critical paths, retries, errors, tokens, and cost |
| understand an unfamiliar codebase | [ArchLens](https://github.com/mockingbird777/archlens) | interactive dependencies, cycles, and hotspots |
| investigate noisy production logs locally | [LogLoom](https://github.com/mockingbird777/logloom) | redacted patterns, anomalies, and a shareable report |
| stop breaking OpenAPI changes in CI | [SpecSentinel](https://github.com/mockingbird777/specsentinel) | human, Markdown, JSON, HTML, or SARIF contract diff |
| find the right capability for an agent task | [Task2Tool](https://github.com/mockingbird777/task2tool) | a ranked, explainable shortlist of skills and tools |

## Open-source projects

<table>
  <tr>
    <td width="33%" valign="top">
      <h3><a href="https://github.com/mockingbird777/archlens">ArchLens</a></h3>
      <p>Turn a repository into an interactive dependency map. Find cycles, architectural hotspots, and high-coupling files without sending source code anywhere.</p>
      <p><code>npx --yes github:mockingbird777/archlens . -o report.html</code></p>
      <a href="https://mockingbird777.github.io/archlens/">Live report ↗</a> · <a href="https://github.com/mockingbird777/archlens/stargazers">☆ Star</a>
    </td>
    <td width="33%" valign="top">
      <h3><a href="https://github.com/mockingbird777/logloom">LogLoom</a></h3>
      <p>Weave noisy logs into a private, shareable investigation report with automatic parsing, redaction, pattern clustering, latency percentiles, and anomaly signals.</p>
      <p><code>npx --yes github:mockingbird777/logloom analyze app.log --html report.html</code></p>
      <a href="https://mockingbird777.github.io/logloom/">Live report ↗</a> · <a href="https://github.com/mockingbird777/logloom/stargazers">☆ Star</a>
    </td>
    <td width="33%" valign="top">
      <h3><a href="https://github.com/mockingbird777/specsentinel">SpecSentinel</a></h3>
      <p>Catch breaking and security-relevant OpenAPI changes before they reach production. Human, Markdown, JSON, and SARIF output make it equally useful locally and in CI.</p>
      <p><code>npx --yes github:mockingbird777/specsentinel old.yaml new.yaml</code></p>
      <a href="https://mockingbird777.github.io/specsentinel/">Live report ↗</a> · <a href="https://github.com/mockingbird777/specsentinel/stargazers">☆ Star</a>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <h3><a href="https://github.com/mockingbird777/task2tool">Task2Tool</a></h3>
      <p>Turn a natural-language task into a ranked shortlist of local skills, prompts, MCP servers, agents, and portable catalogs—without bloating the context window.</p>
      <p><code>npx --yes github:mockingbird777/task2tool find "review this PR" --root ./agents</code></p>
      <a href="https://mockingbird777.github.io/task2tool/">Live catalog ↗</a> · <a href="https://github.com/mockingbird777/task2tool/stargazers">☆ Star</a>
    </td>
    <td width="33%" valign="top">
      <h3><a href="https://github.com/mockingbird777/hooktripwire">HookTripwire</a></h3>
      <p>Audit coding-agent hooks and automation before execution. Catch dangerous commands, broad permissions, secret exfiltration, and mutable dependencies offline.</p>
      <p><code>npx --yes github:mockingbird777/hooktripwire .</code></p>
      <a href="https://mockingbird777.github.io/hooktripwire/">Security lab ↗</a> · <a href="https://github.com/mockingbird777/hooktripwire/stargazers">☆ Star</a>
    </td>
    <td width="33%" valign="top">
      <h3><a href="https://github.com/mockingbird777/spangarden">SpanGarden</a></h3>
      <p>Grow raw AI-agent traces into critical paths, retry and loop signals, latency, tool/model usage, token totals, and opt-in local cost estimates.</p>
      <p><code>npx --yes github:mockingbird777/spangarden --demo</code></p>
      <a href="https://mockingbird777.github.io/spangarden/">Live trace ↗</a> · <a href="https://github.com/mockingbird777/spangarden/stargazers">☆ Star</a>
    </td>
  </tr>
</table>

## What I optimize for

- **Local-first privacy.** Your code, logs, and API contracts stay on your machine.
- **Fast time to value.** Every project has a useful one-command path and realistic examples.
- **Automation without lock-in.** Stable JSON output, meaningful exit codes, and CI-ready workflows.
- **Agentic systems with guardrails.** Discover only what a task needs, inspect what automation may do, and explain what a run actually did.
- **Trustworthy internals.** Deterministic algorithms, documented trade-offs, tests, and no mystery cloud service.

## The sixty-second tour

```bash
# Map dependencies and cycles in the current repository
npx --yes github:mockingbird777/archlens . --output archlens-report.html

# Investigate a production log without uploading it
npx --yes github:mockingbird777/logloom analyze ./app.ndjson --html incident-report.html

# Protect an API contract in CI
npx --yes github:mockingbird777/specsentinel ./openapi.base.yaml ./openapi.next.yaml --format sarif

# Find the smallest useful set of agent capabilities for a task
npx --yes github:mockingbird777/task2tool find "review a pull request" --root ./agents

# Audit AI-agent hooks before they execute
npx --yes github:mockingbird777/hooktripwire .claude .cursor .github/workflows

# Investigate an agent trace locally
npx --yes github:mockingbird777/spangarden ./trace.json --format html --output trace-report.html
```

Each repository includes examples, architecture notes, a security policy, contribution guidance, and a public roadmap. If a tool saves you time, a star helps more developers discover it. Bug reports and focused pull requests are very welcome.

<p align="center">
  <sub>Local-first by design · Open source under the MIT License</sub>
</p>
