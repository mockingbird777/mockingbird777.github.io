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

**[HookTripwire](https://github.com/mockingbird777/hooktripwire)** statically audits agent hooks, then HookGraph connects configuration to provable repository-local scripts and their findings—without executing a scanned command or uploading your configuration.

```bash
npx --yes github:mockingbird777/hooktripwire#v0.3.0 .claude .cursor .github/workflows --map-hooks
```

[**Open the interactive security lab →**](https://mockingbird777.github.io/hooktripwire/) · [Read the threat model](https://github.com/mockingbird777/hooktripwire#security-model) · [☆ Star HookTripwire](https://github.com/mockingbird777/hooktripwire)

## Pick the tool for the question you have

| I need to… | Start with | Result |
|---|---|---|
| review AI-agent hooks before they run | [HookTripwire](https://github.com/mockingbird777/hooktripwire) | terminal, JSON, SARIF, or HTML security findings |
| inspect which failed retries have recovery evidence | [SpanGarden](https://github.com/mockingbird777/spangarden) | a high-confidence Recovery Ledger with timing and usage evidence |
| estimate the blast radius of an edited file | [ArchLens](https://github.com/mockingbird777/archlens) | affected importers and bounded shortest-path witnesses |
| find events that tend to precede a failure | [LogLoom](https://github.com/mockingbird777/logloom) | bounded precursor candidates with support, lift, and timing |
| catch API access being silently broadened | [SpecSentinel](https://github.com/mockingbird777/specsentinel) | security alternatives and OAuth scope changes in every report |
| assemble complementary agent capabilities | [Task2Tool](https://github.com/mockingbird777/task2tool) | marginal lexical coverage and explicit uncovered task terms |

## Open-source projects

<table>
  <tr>
    <td width="33%" valign="top">
      <h3><a href="https://github.com/mockingbird777/archlens">ArchLens</a></h3>
      <p>Trace reverse change impact from edited files to affected importers, with deterministic shortest witnesses, explicit safety limits, and unmatched-input disclosure.</p>
      <p><code>npx --yes github:mockingbird777/archlens#v0.3.0 . --impact src/core.ts -o report.html</code></p>
      <a href="https://mockingbird777.github.io/archlens/">Live report ↗</a> · <a href="https://github.com/mockingbird777/archlens">Source / star</a>
    </td>
    <td width="33%" valign="top">
      <h3><a href="https://github.com/mockingbird777/logloom">LogLoom</a></h3>
      <p>Surface candidate failure precursors from already-redacted, same-service event sequences, ranked by support and lift and clearly labeled as association—not causality.</p>
      <p><code>npx --yes github:mockingbird777/logloom#v0.3.0 analyze app.log --precursors --html report.html</code></p>
      <a href="https://mockingbird777.github.io/logloom/">Live report ↗</a> · <a href="https://github.com/mockingbird777/logloom">Source / star</a>
    </td>
    <td width="33%" valign="top">
      <h3><a href="https://github.com/mockingbird777/specsentinel">SpecSentinel</a></h3>
      <p>Catch breaking changes and declared access broadening: anonymous alternatives, removed OAuth/OpenID scopes, and newly added weaker security choices.</p>
      <p><code>npx --yes github:mockingbird777/specsentinel#v0.3.0 old.yaml new.yaml</code></p>
      <a href="https://mockingbird777.github.io/specsentinel/">Live report ↗</a> · <a href="https://github.com/mockingbird777/specsentinel">Source / star</a>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <h3><a href="https://github.com/mockingbird777/task2tool">Task2Tool</a></h3>
      <p>Compose complementary skills, prompts, MCP servers, and agents by marginal lexical coverage—then expose exactly which task terms remain uncovered.</p>
      <p><code>npx --yes github:mockingbird777/task2tool#v0.3.0 compose "review and test this PR" --root ./agents</code></p>
      <a href="https://mockingbird777.github.io/task2tool/">Live composer ↗</a> · <a href="https://github.com/mockingbird777/task2tool">Source / star</a>
    </td>
    <td width="33%" valign="top">
      <h3><a href="https://github.com/mockingbird777/hooktripwire">HookTripwire</a></h3>
      <p>HookGraph traces statically provable local references from agent hook configuration to scripts and findings, with bounded traversal and explicit unknown paths.</p>
      <p><code>npx --yes github:mockingbird777/hooktripwire#v0.3.0 . --map-hooks</code></p>
      <a href="https://mockingbird777.github.io/hooktripwire/">Security lab ↗</a> · <a href="https://github.com/mockingbird777/hooktripwire">Source / star</a>
    </td>
    <td width="33%" valign="top">
      <h3><a href="https://github.com/mockingbird777/spangarden">SpanGarden</a></h3>
      <p>Recovery Ledger identifies only high-confidence serial retries that end in a non-error span, preserving auditable attempt IDs, timing, tokens, and local cost evidence.</p>
      <p><code>npx --yes github:mockingbird777/spangarden#v0.2.0 --demo</code></p>
      <a href="https://mockingbird777.github.io/spangarden/">Live trace ↗</a> · <a href="https://github.com/mockingbird777/spangarden">Source / star</a>
    </td>
  </tr>
</table>

## What I optimize for

- **Local-first analysis.** Analyzed code, logs, traces, and API contracts are not uploaded to a hosted backend.
- **Fast time to value.** Every project has a useful one-command path and realistic examples.
- **Automation without lock-in.** Stable JSON output, meaningful exit codes, and CI-ready workflows.
- **Agentic systems with guardrails.** Discover only what a task needs, inspect what automation may do, and explain what a run actually did.
- **Trustworthy internals.** Deterministic algorithms, documented trade-offs, tests, and no mystery cloud service.

## The sixty-second tour

```bash
# Map dependencies and cycles in the current repository
npx --yes github:mockingbird777/archlens#v0.3.0 . --impact src --output archlens-report.html

# Investigate a production log without uploading it
npx --yes github:mockingbird777/logloom#v0.3.0 analyze ./app.ndjson --precursors --html incident-report.html

# Protect an API contract in CI
npx --yes github:mockingbird777/specsentinel#v0.3.0 ./openapi.base.yaml ./openapi.next.yaml --format sarif

# Find the smallest useful set of agent capabilities for a task
npx --yes github:mockingbird777/task2tool#v0.3.0 compose "review and test a pull request" --root ./agents

# Audit AI-agent hooks before they execute
npx --yes github:mockingbird777/hooktripwire#v0.3.0 .claude .cursor .github/workflows --map-hooks

# Investigate an agent trace locally
npx --yes github:mockingbird777/spangarden#v0.2.0 ./trace.json --format html --output trace-report.html
```

Each repository includes examples, architecture notes, a security policy, contribution guidance, and a public roadmap. If a tool saves you time, a star helps more developers discover it. Bug reports and focused pull requests are very welcome.

<p align="center">
  <sub>Local-first by design · Open source under the MIT License</sub>
</p>
