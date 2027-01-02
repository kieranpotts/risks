# ⚠️ Risk Register

<!-- Agents MUST read `./AGENTS.md`. This document is primarily for humans. -->

**A template for capturing the outcomes of threat modeling workshops**, and for
tracking security and privacy risks over time via version control.

Use the risk register to check which security and privacy risks [Project Name]
faces today. Each row records the likelihood and impact of a risk, the team's
response, and the risk that remains. Update the row as circumstances change.

Use the workshop reports to see what the team examined and found on a given
date. Each report records the scope, the frameworks used, and the threats
identified. Once merged, a report stays unchanged.

For reviews of the structure and maintainability of the code and data, see
[architecture audits](https://github.com/kieranpotts/audits).

> [!NOTE]
> This is a reference implementation of
> [TS-54](https://kieranpotts.com/standards/054),
> a technical standard for running threat modeling workshops and maintaining
> a risk register.

## Contents

- [**Register**](./risks/REGISTER.md) — The living register of tracked risks.

- [**Reports**](./risks/) — The permanent archive of reports from threat
  modeling workshops, one directory per workshop.

  - The [`INDEX`](./risks/INDEX.md) lists every report merged into
    `latest/main`, newest first.

  - Use the [`TEMPLATE`](./risks/TEMPLATE.md) to start a new threat modeling
    workshop report.

- [**Contributing**](./CONTRIBUTING.md) — Step-by-step instructions for running
  a threat modeling workshop and maintaining the register.

- [**Agents**](./AGENTS.md) and [**Skills**](./.agents/skills/) — Guidance and
  reusable workflows for coding agents.

- [**Documentation**](./docs/) — General guidance on threat modeling, risk
  rating, and keeping the register current.

## Ecosystem

Use these eight repositories to answer different questions about the same
system.

- [**💡 Product Ideas**](https://github.com/kieranpotts/ideas) — What should we
  build next, and why?

- [**📋 Software Requirements Specification (SRS)**](https://github.com/kieranpotts/specs)
  — What does the system do today? What changes have been proposed?

- [**📐 Design Docs**](https://github.com/kieranpotts/design) —
  How is the production system structured, and how do its parts interact?

- [**🗺️ Delivery Plans**](https://github.com/kieranpotts/plans) —
  Which tasks depend on each other, and what will ship next?

- [**🔬 Research Reports**](https://github.com/kieranpotts/research) —
  What does the outside evidence say, and how sure are we?

- [**💬 Requests for Comments (RFCs)**](https://github.com/kieranpotts/rfc) —
  Which technical options did the team consider, and why did it choose one?

- [**🔍 Architecture Audits**](https://github.com/kieranpotts/audits) —
  What structural problems did reviewers find in the code and data?

- [**⚠️ Risk Register**](https://github.com/kieranpotts/risks) (this repository)
  — Which security and privacy risks remain, and how are they being managed?

The [**✨ Agent Skills**](https://github.com/kieranpotts/skills) collection
helps automate workflows across these repositories.

Separate repositories are useful when several teams or codebases share the
same documentation. For a standalone project, such as a small library, you
can keep the documentation alongside the code.

-----

Copyright © 2020-present Kieran Potts, [CC0 license](./LICENSE.txt)
