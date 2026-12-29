# [Project Name] – Risk Register

> [!IMPORTANT]
> The capitalized words REQUIRED, MUST, MUST NOT, RECOMMENDED, SHOULD,
> SHOULD NOT, OPTIONAL, and MAY are to be interpreted as described in
> [IETF RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

## Project overview

A template for a security and privacy risk register, pairing a living register
of tracked risks and their mitigations with an append-only log of threat
modeling workshop reports.

This repository is documentation, not code. There is nothing to build, lint,
or run.

## Project structure

- **`risks/`** — The risk register and workshop reports.

  - **`risks/REGISTER.md`** is the living register of tracked risks. It is the
    single source of truth for where each identified risk stands right now.

  - **`risks/INDEX.md`** is the append-only catalog of every threat modeling
    workshop held.

  - **`risks/TEMPLATE.md`** is the starting point for a new workshop report.

  - **`risks/YYYY-MM-DD-<slug>/`** is one workshop report, dated by when the
    workshop was held.

- **`docs/`** — General guidance for humans and agents on threat modeling,
  risk rating, and instructions for maintaining the register.

## Workflow

There are no lifecycle states. The register is updated in place.

### Workshop reports

1.  Scope the workshop and choose frameworks: STRIDE at minimum, plus LINDDUN
    (privacy), OWASP, etc. Gather architecture, data-flow, and deployment
    diagrams, and any previous report. Hold the workshop.

2.  Branch off `latest/main` as `latest/report/<slug>`. Write
    `risks/YYYY-MM-DD-<slug>/README.md` from the template, with its metadata
    header, and prepend a row to `risks/INDEX.md`.

3.  Update `risks/REGISTER.md`. Assign new references only to new risks.

4.  Commit as `create: <description>`, description all lowercase. Open a draft
    PR with the same title.

5.  Mark it ready for review. Once settled, squash-merge using the PR title, and
    delete the branch.

### Register updates between workshops

1.  Branch off `latest/main` as `latest/register/<slug>`.

2.  Update affected rows: mitigation status, severity, residual risk, review
    date.

3.  Commit as `update: <description>` and open a PR.

4.  Merge once the change is real, eg. the mitigation has shipped.

## Tools

- **`make format`** — Format the Markdown files, in place. To format only some
  files, run `./run/format <file>...` directly.

## Rules

- Write in American English.

- Reports MUST be dated, scoped, and cite the exact system context assessed.

- Threats MUST be classified by a named framework and rated by likelihood and
  impact on a consistent scale.

- The register is the single source of truth for status: one row per risk,
  updated in place.

- Every row MUST record a mitigation (or reasoned acceptance) and residual risk.

- Merged reports MUST NOT be edited. Reassess with a new workshop.

- Record only: MUST NOT change code or actively exploit the system. Mitigation
  work is tracked in the code repository's issue tracker, linked from here.

- The issue tracker here is only for maintenance of this repository.

- Agents SHOULD use `tmp/` at the repository root as their scratchpad. Create
  the directory as needed. Git ignores its contents.

## Skills

The `.agents/skills/` directory provides on-demand skills for running workshops
and managing the risk register. See the `README` in that directory for
descriptions of the available skills and their triggers. It is RECOMMENDED to
use these skills to drive the workflow.

`.claude/skills` is a symlink to `.agents/skills` for auto-discovery by
Claude Code.

## References

The following technical standards (TS) govern this project. Fetch and ingest
the relevant standards as needed for the task.

- [**TS-54: Threat Modeling**](https://kieranpotts.com/standards/054/AGENTS.md)
- [**TS-25: Technical Documentation**](https://kieranpotts.com/standards/025/AGENTS.md)
- [**TS-26: Technical Writing Style Guide**](https://kieranpotts.com/standards/026/AGENTS.md)
- [**TS-9: Version Control**](https://kieranpotts.com/standards/009/AGENTS.md)
