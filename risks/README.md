# Risks

This directory holds the risk register and reports from threat modeling
workshops for [Project Name].

The workshop reports capture the system context assessed, the threat modeling
frameworks applied (eg. STRIDE), and the threats identified in the workshop.
The register tracks how the team responds to each risk over time.

## Structure

```
risks/
├── REGISTER.md         # The living register of tracked risks. Updated in place.
├── INDEX.md            # The catalog of merged reports, newest first.
├── TEMPLATE.md         # Template for a new workshop report.
└── YYYY-MM-DD-<slug>/  # One workshop report, dated by when it was held.
    ├── README.md       # The main entry point to the workshop report.
    └── …               # Diagrams, data-flow models, or other evidence.
```

## Workflow

1.  [Scope the workshop](../CONTRIBUTING.md#report-a-workshop) and gather
    the diagrams and reports needed for the assessment.
2.  Copy the [report template](./TEMPLATE.md) to `YYYY-MM-DD-<slug>/README.md`
    on a `latest/report/<slug>` branch. Use the workshop date and a short,
    hyphenated description of the scope.
3.  Record the findings and link to supporting files in the same directory.
4.  Add the report to the [index](./INDEX.md) and update the
    [register](./REGISTER.md) with new and reassessed risks.
5.  Submit the changes in a draft pull request. Mark it ready for review,
    resolve comments, and squash-merge into `latest/main`.
