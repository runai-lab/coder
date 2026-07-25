# RunAI Coder

**RunAI Coder is an agentic coding CLI that lives in your terminal.** Describe
what you want in plain language; Coder plans the work, edits your files, runs
your tests, and shows you exactly what changed — at a fraction of typical
token cost.

<!-- demo.gif slot: clean session recording (wr2 webp source), caption:
     savings indicator 2.0x→5.1x during a real task -->

> **This repository does not contain the source code for RunAI Coder.**
> It is the official home for installation instructions, documentation,
> release notes, and the public issue tracker.

## Install

```sh
curl -fsSL https://run.ceo/coder/install.sh | sh
```

Downloads and full install options: [run.ceo/coder](https://run.ceo/coder)

## Quickstart

```sh
cd your-project
coder
> fix the failing test in auth_test.go and explain the root cause
```

Coder reads your repo, proposes a plan, makes the edits, and runs the tests.
You review and approve every change before it lands.

## Performance

Coder is measured continuously on real production workloads. Every number
below links to the public methodology and per-run ledger at
[run.ceo/coder/perf](https://run.ceo/coder/perf):

- **2.83x** median cost efficiency (p10-p90 2.26-3.08x, n=7,222)
- **$0.26/M** effective token cost vs **$10/M** list ≈ **2.6%**
- **SWE-bench parity:** Lite 10/10 both; Pro 15/18 vs 16/18; Fisher p=1.0

The measured-vs-priced boundary and measurement window are documented on the
[perf page](https://run.ceo/coder/perf).

## What's in this repository

This repository does not contain the source code for RunAI Coder. It is the
official home for installation instructions, documentation, release notes,
and the public issue tracker.

- [`CHANGELOG.md`](CHANGELOG.md) — release notes, updated with every release
- [Documentation](https://run.ceo/docs) — guides, reference, and FAQs
- [Issues](https://github.com/runai-labs/coder/issues) — bug reports and feature
  requests, triaged in the open
- [Releases](https://run.ceo/coder) — installers ship through the production
  update feed at [run.ceo/coder](https://run.ceo/coder)

## Feedback & issues

Found a bug or want a feature? [Open an issue](https://github.com/runai-labs/coder/issues)
— we read all of them. Please use the bug report or feature request template so
we can act on it quickly. For security vulnerabilities, do not open a public
issue; see [SECURITY.md](.github/SECURITY.md).

## Documentation

Full documentation lives at [run.ceo/docs](https://run.ceo/docs): installation
details, configuration, permissions model, and data policy.

## Acknowledgements

Built on the open-source [codex](https://github.com/openai/codex) CLI/agent by
OpenAI, licensed under Apache-2.0. Upstream attribution notices are reproduced
in [NOTICE.md](NOTICE.md). Thanks to the codex maintainers and contributors.

## Legal

© 2026 RunAI. All rights reserved. RunAI Coder is proprietary software.
Use of RunAI Coder is governed by the [RunAI Terms of Service](https://run.ceo/terms).
