# Agent skills

The following skills are available to support the management of the risk
register and the lifecycle of threat modeling workshop reports via AI agents.

- **[draft-report](./draft-report/):** \
  Scaffolds a blank report to capture the findings from a new threat
  modeling workshop.
  Cuts a `latest/report/<slug>` branch from `latest/main`, prepares a fresh
  report from the template, and opens a pull request in a draft state.
  It does not run the assessment — the workshop is authored into the report
  this skill creates.

- **[review-report](./review-report/):** \
  Checks the report has enough substance for review, and takes the pull
  request out of draft.

- **[complete-report](./complete-report/):** \
  Checks the workshop report and merges it into the `latest/main` trunk.

- **[update-register](./update-register/):** \
  Updates the living risk register in place — mitigations shipped, reviews
  due, or risks retired — without a workshop.
  This is the only skill here that operates on the register rather than on a
  workshop report. A workshop seeds its register rows on the report's own
  branch; once that report has landed in `latest/main` it is frozen, and every
  further change to those rows goes through this skill.

## Workflow

```mermaid
flowchart LR
  draft["🤖<br/><b>draft-report</b>"]:::agentic
  workshop["🧑<br/>run the workshop,<br/>write findings and<br/>register rows"]:::anthropic
  review["🤖<br/><b>review-report</b>"]:::agentic
  complete["🤖🧑<br/><b>complete-report</b>"]:::interactive
  update["🤖🧑<br/><b>update-register</b>"]:::interactive

  draft ==> workshop
  workshop ==> review
  review ==> complete
  complete -.-> update

  classDef agentic fill:#cce5ff,stroke:#004085,color:#004085,stroke-width:2px
  classDef scripted fill:#e2e3e5,stroke:#4b5157,color:#383d41,stroke-width:1px
  classDef interactive fill:#cce5ff,stroke:#004085,color:#004085,stroke-width:2px,stroke-dasharray:6 3
  classDef anthropic fill:#d4edda,stroke:#155724,color:#155724,stroke-width:2px,stroke-dasharray:6 3
```

The skills in this project are focused on the mechanics of managing the
lifecycle of threat modeling workshop reports and the risk register. For help
with the threat modeling process itself — running a workshop and identifying new
and changed threats — you may instruct agents to use the
[**probe**](https://github.com/kieranpotts/skills/tree/latest/dev/skills/probe)
skill in my global skills collection.


## Compatibility

These skills are compatible with the [Agent Skills](https://agentskills.io/)
convention. Most agent harnesses support this convention natively, but
workarounds may be required for harnesses that do not.
