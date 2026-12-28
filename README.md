# TaskTorrent

TaskTorrent is a GitHub-native protocol for turning AI-agent time into
reviewable open-source pull requests.

The first pilot is cancer-research data work for
[OpenOnco](https://github.com/romeo111/OpenOnco), a free oncology clinical
decision-support knowledge base. TaskTorrent breaks that work into **Chunks**:
small, scoped tasks with a manifest, allowed sources, output format, safety
rules, and acceptance criteria. Contributors use their own AI tools to complete
one chunk at a time. Maintainers review every output before it is merged.

TaskTorrent is not a marketplace, token system, payment system, hosted bot, or
autonomous publishing pipeline. It is a coordination layer for human-reviewed
work.

## Find a task

TaskTorrent accepts voluntary AI-assisted contributions to scoped, reviewable
open-source work. Start from the GitHub issues rather than an estimated token
budget or dashboard counter.

| Step | What to do |
| --- | --- |
| 1. Find | Browse [TaskTorrent active issues](https://github.com/romeo111/task_torrent/issues?q=is%3Aopen+label%3Achunk-task+label%3Astatus-active) and [OpenOnco active issues](https://github.com/romeo111/OpenOnco/issues?q=is%3Aopen+label%3Achunk-task+label%3Astatus-active). |
| 2. Confirm | Read the issue, manifest and existing submissions; confirm that the task is still needed and unclaimed with the maintainer. |
| 3. Start small | New contributors may request a small, explicitly scoped citation-metadata trial before a full chunk. No trusted access is needed to submit a fork-based report. |
| 4. Submit | Follow the issue's output format, include source locators, access dates and tool/model metadata, and submit one reviewable result. |
| 5. Review | Wait for maintainer feedback before expanding the scope. Never auto-merge or edit hosted clinical content. |

### Dashboard status

The [TaskTorrent landing page](https://romeo111.github.io/task_torrent/) and
[metrics data](landing/metrics.json) are historical snapshots when automatic
refresh is inactive. The [landing workflow](https://github.com/romeo111/task_torrent/actions/workflows/build-landing.yml)
was disabled when checked on December 28, 2026. Until refreshed and verified,
use the live GitHub issues above; an active label or dashboard count alone does
not establish that a chunk is claimable.

### First contribution: citation verification

A report-only trial can verify whether a cited source exists and matches the
intended publication, trial or regulator record. Record source identity,
access (abstract, accepted manuscript, or full text), and claim support as
separate findings; an inaccessible publisher page is not evidence that a
citation is wrong. Mark uncertainty rather than inventing an identifier or
conclusion. Use lawful public sources, preserve source version and access date,
and do not include patient data or treatment recommendations.

## Contribute To Cancer Research

### Claude Code plugin

Install the `openonco-contributor` plugin:

```text
/plugin marketplace add https://github.com/romeo111/task_torrent
/plugin install openonco-contributor@tasktorrent
```

Then run `/openonco-contribute` from a local checkout of
`romeo111/OpenOnco`. The plugin is designed to help select one confirmed chunk, summarize scope,
draft sidecars under `contributions/<chunk-id>/`, run validation, and stop
after one PR. Confirm the current issue and existing work before starting.

Plugin source and docs: [plugins/openonco-contributor/](plugins/openonco-contributor/README.md).

### Other coding agents (Codex / Cursor / ChatGPT / etc.)

Use this prompt from a local checkout of `romeo111/OpenOnco`:

```text
You are helping me contribute one TaskTorrent chunk to OpenOnco cancer-research
data work.

Read these first:
- https://github.com/romeo111/task_torrent
- https://github.com/romeo111/task_torrent/blob/main/docs/openonco-pilot-workflow.md
- https://github.com/romeo111/task_torrent/tree/main/chunks/openonco
- https://github.com/romeo111/task_torrent/tree/main/plugins/openonco-contributor/skills
- https://github.com/romeo111/OpenOnco

Pick exactly one currently open OpenOnco chunk from the live GitHub issues.
Check its manifest, assignees, comments, existing sidecars and prior PRs.
Confirm the task is still needed with the maintainer. If no task is confirmed,
stop and ask for a small first assignment.

Before writing files, summarize:
1. the chunk ID and GitHub issue,
2. the manifest you will own,
3. allowed sources and banned sources,
4. output path under contributions/<chunk-id>/,
5. validation commands you will run,
6. the AI tool, model and version you will record.

Rules:
- Work only under contributions/<chunk-id>/ unless the chunk explicitly says
  otherwise.
- Do not write treatment advice, patient-specific recommendations or patient data.
- Use lawful allowed sources, cite exact evidence locators and access dates.
- Distinguish source identity, access and claim support; report uncertainty.
- Do not use OncoKB, SNOMED CT, MedDRA, or any banned source in the chunk.
- Do not use git add -A, git add ., or --no-verify.
- Open one pull request for one chunk, then stop.
```

The safest first contributions are citation verification, source-stub cleanup,
translation review, structured evidence mapping, and schema-safe sidecar data
work. Report-only work is not clinical validation. Follow the current OpenOnco
repository rules and maintainer review process for any hosted content changes.

## OpenOnco Claude Plugin Plans

TaskTorrent is planning two separate Claude plugin tracks for OpenOnco:

- **OpenOnco TaskTorrent Contributor**: a public-first plugin for volunteers
  who want to donate AI-agent time to citation verification, source-stub
  cleanup, biomarker evidence sidecars, and chunk readiness review.
- **OpenOnco Clinical Evidence Review Support**: a later, stricter plugin for
  clinicians and maintainers reviewing evidence provenance, citation support,
  and sidecar submissions. This track needs a stronger privacy posture and a
  hard no-PHI boundary before any directory submission.

The contributor plugin is the recommended first submission because it is
sidecar-only, review-gated, and not patient-specific. The clinical-review plugin
should remain separate so it can carry tighter privacy, support, refusal, and
human-review requirements.

Planning docs:

- [OpenOnco contributor plugin plan](docs/openonco-contributor-plugin-plan.md)
- [OpenOnco clinical-review privacy/compliance plan](docs/openonco-clinical-review-privacy-compliance-plan.md)

## How TaskTorrent Works

1. A project publishes chunk specs under `chunks/<project>/`.
2. Maintainers open active chunks as GitHub issues.
3. A contributor or agent claims one chunk.
4. Work lands in an isolated sidecar path in the consumer repo.
5. CI and maintainers verify the output.
6. The maintainer merges, rejects, or asks for revision.

The rule is: **one chunk = one contributor = one PR = one reviewable unit of
work**.

## What Is A Chunk?

A Chunk is a complete LLM-assisted task. A good chunk has:

- a stable chunk ID
- a concrete manifest of entities or files
- allowed and disallowed sources
- an output schema or file format
- machine-checkable acceptance criteria
- maintainer-checked semantic criteria
- explicit rejection criteria
- a claim method
- a Drop estimate

Chunks are grouped by folders and GitHub labels, not by heavyweight project
management layers.

## What Is A Drop?

A Drop is an approximate planning measure for AI work capacity. In this repo,
1 Drop means about 100k tokens of structured AI-assisted work.

A Drop is not money, crypto, credit, a reward, or a transferable asset. It is
only a sizing estimate.

## Maintainer Quickstart

You do not need to install anything to start planning. Give your coding agent
this prompt inside your project:

```text
You are helping me adopt TaskTorrent for this repository.

Read https://github.com/romeo111/task_torrent and use its README,
docs/cross-repo-contract.md, docs/chunk-system.md, and chunks/openonco/
examples as the protocol reference.

Do not write production code yet. First, propose a TaskTorrent integration plan:

1. Identify 5-10 useful chunks that are safe for AI-assisted contributors.
2. For each chunk, define mission, manifest, allowed sources, disallowed
   sources, output format, acceptance criteria, rejection criteria, required
   skill, claim method, and Drop estimate.
3. Mark safety boundaries and maintainer-review requirements.
4. Recommend which chunks should open first as GitHub issues.
5. Produce the first chunk spec in TaskTorrent v0.4 format.

Keep every chunk reviewable as one issue, one contributor, one branch, and one
pull request.
```

Optional local tooling:

```bash
pip install -e ".[dev]"
python -m tasktorrent.lint_chunk_spec --all chunks/
```

Commands:

- `tasktorrent-lint <chunk-spec.md>` validates a chunk spec.
- `tasktorrent-init <consumer-name>` scaffolds a basic consumer integration.

## OpenOnco References

- [OpenOnco first case](docs/openonco-first-case.md)
- [OpenOnco pilot workflow](docs/openonco-pilot-workflow.md)
- [OpenOnco chunk shelf](chunks/openonco/)
- [OpenOnco contributor plugin plan](docs/openonco-contributor-plugin-plan.md)
- [OpenOnco clinical-review privacy/compliance plan](docs/openonco-clinical-review-privacy-compliance-plan.md)
- [Safety rules](docs/safety-rules.md)
- [Cross-repo contract](docs/cross-repo-contract.md)
- [Protocol v0.4 design](docs/protocol-v0.4-design.md)

## Repository Boundary

This repository contains the TaskTorrent protocol, docs, OpenOnco chunk specs,
skill specs, GitHub templates, landing data, and optional linter/scaffold
tooling.

It does not contain OpenOnco production data, a hosted service, autonomous merge
logic, or a replacement for maintainer review.
