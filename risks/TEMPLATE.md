# Workshop title, eg. "Payment flow threat model"

- **Facilitator:** Your Name [@your-github-handle] (security champion)
- **Participants:**
  - **Business stakeholder:** _____
  - **Technical architect:** _____
  - **Development lead:** _____
  - **Security analyst:** _____
  - **Privacy officer:** _____
  - **Other stakeholders:** _____
- **Workshop date:** YYYY-MM-DD
- **PR:** #...
- **Scope:** `owner/repo@<commit>` or the services and data flows assessed
- **Frameworks:** STRIDE, LINDDUN, OWASP Top 10, …

## Summary

Summarize the most important security and privacy risks in one paragraph.
Which assets are exposed, and who could be affected?

## Business context

Why does the system exist, and what business value does it provide? What are the
critical business functions?

Who are the key stakeholders?

What is the business impact of a security or privacy failure – financial,
reputational, regulatory, operational?

## Technical scope

Where are the system boundaries? Which components did the workshop cover?
What did it exclude?

What is the technology stack? What are the deployment environments and the
integration points with other (out-of-scope) systems?

## System decomposition

How does the system work? Include or link to architecture diagrams, data-flow
diagrams, and other models used in the workshop.

### Key components

| Component | Description | Trust level                        | Data handled |
| --------- | ----------- | ---------------------------------- | ------------ |
| …         | …           | TRUSTED / SEMI-TRUSTED / UNTRUSTED | …            |

### Data flows

| Source | Destination | Data type | Protocol | Authentication |
| ------ | ----------- | --------- | -------- | -------------- |
| …      | …           | …         | …        | …              |

### Sensitive assets

| Asset | Sensitivity | Integrity req. | Availability req. | Privacy concern |
| ----- | ----------- | -------------- | ----------------- | --------------- |
| …     | …           | …              | …                 | …               |

### Entry points

Which interfaces allow people or other systems to interact with the system?

### Trust boundaries

Where does data cross a trust boundary, such as the boundary between the
public internet and an internal network?

## Threat assessment

Assess each component, data flow, and asset using the selected frameworks.
Choose one of the two table formats below and remove the unused example.
Apply the same likelihood and impact scales throughout.

| Ref | Component / Flow | Description | Type      | Countermeasures | Likelihood | Impact   | Severity |
| --- | ---------------- | ----------- | --------- | --------------- | ---------- | -------- | -------- |
| TA1 | …                | …           | SPOOFING  | …               | POSSIBLE   | CRITICAL | HIGH     |
| TA2 | …                | …           | TAMPERING | …               | …          | …        | …        |
| TA3 | …                | …           | …         | …               | …          | …        | …        |

Alternatively, assess each critical component against the full list of threat
types (the STRIDE categories, or the OWASP Top 10), one table per component,
to check whether each attack vector can compromise a sensitive asset.

### Component or data flow under review

| Threat type | Threat description | Asset at risk | Countermeasures | Likelihood | Impact | Severity |
| ----------- | ------------------ | ------------- | --------------- | ---------- | ------ | -------- |
| Spoofing    | ...                | ...           | ...             | ...        | ...    | ...    |
| Tampering   | ...                | ...           | ...             | ...        | ...    | ...    |
| Repudiation | ...                | ...           | ...             | ...        | ...    | ...    |
| Disclosure  | ...                | ...           | ...             | ...        | ...    | ...    |
| DoS         | ...                | ...           | ...             | ...        | ...    | ...    |
| Elevation   | ...                | ...           | ...             | ...        | ...    | ...    |

## Risks raised

List each tracked risk by its register reference and short name. Reuse the
reference for an existing risk. Link to the register from the report using
`[risk register](../REGISTER.md)`. Keep current status in the register.

- TA1: Short name
- TA2: Short name

## Mitigation strategies

Explain the agreed response to each risk and why the team chose it. If
the team accepts a risk, record the reasons. Link to the issue tracking
any mitigation work in the relevant code repository.

## Follow-ups

- [ ] Create tickets for mitigation work in the relevant code repositories.
- [ ] Add new risks to the register and update existing entries.
- [ ] Schedule the next threat modeling workshop.
