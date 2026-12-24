# Contributing

<!-- Agents MUST read `./AGENTS.md`. This document is primarily for humans. -->

Use this guide to run a threat modeling workshop, submit the report, and
keep the risk register current. See the [workshop guide](./docs/) for help
identifying threats and rating risks.

See also [TS-54](https://kieranpotts.com/standards/054)
for the technical standard that underpins this process.

> [!IMPORTANT]
> The terms REQUIRED, MUST, MUST NOT, RECOMMENDED, SHOULD, SHOULD NOT,
> OPTIONAL, and MAY have the meanings defined in
> [IETF RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

## Workflow

> [!TIP]
> [Agent skills](./.agents/skills/) are available to help automate some steps in
> this workflow.

### Report a workshop

1.  Choose the systems, services, and data flows to assess. Use STRIDE at
    a minimum. Add LINDDUN for privacy and consider relevant OWASP lists.

2.  Gather architecture, data flow, and deployment diagrams and any previous
    workshop report.

3.  Hold the workshop and [rate the threats](./docs/risk-rating.md).

4.  Branch from `latest/main` as `latest/report/<slug>`, for example
    `latest/report/payment-flow`. Copy the [template](./risks/TEMPLATE.md)
    to `risks/YYYY-MM-DD-<slug>/README.md` using the workshop date.
    Complete the report and add a row to the top of the
    [workshop index](./risks/INDEX.md).

5.  Update the [register](./risks/REGISTER.md). Give each new risk a
    unique reference. Update existing risks in place.

6.  Commit your changes with the message `create: <description>`, where
    `<description>` is a short prose title, written in lowercase, eg.
    `create: payment flow threat model`. Open a pull request as a draft, with
    the same title as the commit message.

7.  Add the pull request number to the report's `PR` field. Commit and
    push that update separately. Mark the pull request ready for review
    and address feedback in the comments.

8.  Once review is settled, squash-merge the pull request, using the PR title as
    the merge-commit message. Delete the `latest/report/*` branch.

### Update the register between workshops

1.  Branch off `latest/main` using the convention `latest/register/<slug>`, eg.
    `latest/register/mfa-rollout` or `latest/register/q3-review`.

2.  Update the affected rows of the [risk register](./risks/REGISTER.md) in
    place – mitigation status, severity, residual risk, and the review date.

3.  Commit with an `update: <description>` message and open a pull request.

4.  Merge it once the change it reflects is real – eg. once the mitigation has
    actually shipped to production.

## Rules

- All artifacts MUST be written in American English.

- Every workshop report MUST be dated, scoped, and cite the exact system context
  assessed.

- Every identified threat MUST be classified using a named framework and rated
  by likelihood and impact, using a consistent scoring scheme.

- The register MUST be treated as the single source of truth for current risk
  status. Each tracked risk lives in exactly one register row, updated in
  place. Status MUST NOT be scattered across workshop reports.

- Every register row MUST record a mitigation strategy (or an explicit, reasoned
  decision to accept the risk) and its residual risk.

- Workshop reports MUST be treated as immutable once merged. To reassess the
  system, hold a new session – a merged report MUST NOT be edited.

- Participants MUST NOT change code or actively exploit the system during
  the assessment. Track mitigation work in the relevant code repository
  and link to the issue from the register.

- The GitHub issue tracker MUST be used only for maintenance work on this
  repository itself.

## Tools

### Pre-commit hooks

The [pre-commit](https://pre-commit.com) framework is RECOMMENDED for
local validation. Install it once for your user account.

```bash
pipx install pre-commit
```

Run the following command in each repository where you want to enable checks.

```bash
pre-commit install
```

This installs the `pre-commit` and `commit-msg` hooks. To change which checks
run, edit [the pre-commit configuration](./.pre-commit-config.yaml).

## Contributor license agreement

<!-- Delete this for closed source projects. -->

By opening a pull request to this repository, you accept and agree to the
following terms and conditions:

- You agree that your contribution may be distributed under the terms of the
  [CC0 1.0 Universal license](./LICENSE.txt), effectively releasing it to
  the public domain.

- You certify that your contribution is either created in whole by you and
  you have the right to distribute it under the designated license, or is
  based on a previous work with a compatible license that permits distribution
  and modification under the designated license.

- You understand and agree that your contribution is public and that a record
  of it, including all personal information you submit with it, is maintained
  indefinitely and may be redistributed consistent with the designated license.
