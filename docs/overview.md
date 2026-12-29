# Overview

A risk register is a living account of the security and privacy risks a system
carries, and how they are being mitigated over time. It is fed primarily by
threat modeling sessions – structured workshops that analyze the system's design
to identify threats before they become incidents.

This repository implements
[TS-54: Threat Modeling](https://kieranpotts.com/standards/054).

## Where to look

- To see **what the team found at a particular workshop**, open the
  [workshop index](../risks/INDEX.md). Each report records the date,
  scope, and findings. Merged reports stay unchanged.
- To see **where a risk stands today**, open the
  [risk register](../risks/REGISTER.md). Update the same row as the team
  mitigates, reassesses, or retires the risk. The register MUST reflect
  the current system. Merge updates alongside the changes they describe.

## Where it sits in the lifecycle

Begin threat modeling during design and repeat it as the system evolves.
Use the [design docs](https://github.com/kieranpotts/design) and
[requirements specification](https://github.com/kieranpotts/specs) to
identify components, data flows, trust boundaries, and sensitive assets.
Include people who understand the product, architecture, and operations.

## Relationship to audits

[Architecture audits](https://github.com/kieranpotts/audits) examine the
static structure of code and data. They exclude security and privacy
findings. Use threat modeling workshops to assess those risks.

If a separate security review identifies a risk between workshops, record
it in the register with a reference to its source. See the
[register update workflow](../.agents/skills/update-register/).
