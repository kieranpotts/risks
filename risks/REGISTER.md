# Risk register

Use this register to check the current security and privacy risks for the
Acme Catalog & Storefront platform. Update each row in place as the team
reviews a risk or deploys a mitigation. Merge changes when they take effect.

See the [workshop index](./INDEX.md) for the original assessments and the
[rating guide](../docs/risk-rating.md) for the scales used below.

## Fields

- **Ref:** Unique reference number, eg. `TA1`. Prefix by source where useful, eg.
  `TA` = threat assessment, `AS` = AppSec/audit, etc.

- **Risk:** Short, descriptive, unique name. Name the affected asset or service.

- **Type:** Threat classification, using a consistent framework (STRIDE,
  LINDDUN, OWASP, etc.).

- **Details:** Where and how the threat occurs. Be specific.

- **Probability:** PROBABLE | LIKELY | POSSIBLE | UNLIKELY | RARE. This is
  the likelihood recorded in the workshop report.

- **Impact:** CATASTROPHIC | CRITICAL | SEVERE | MARGINAL | NEGLIGIBLE

- **Severity:** CRITICAL | HIGH | MEDIUM | LOW — based on likelihood and impact.

- **Mitigation:** The mitigation steps, or an explicit decision to accept the
  risk. Link to the issue or pull request tracking the work.

- **Status:** PENDING | IN PROGRESS | COMPLETED

- **Residual risk:** CRITICAL | HIGH | MEDIUM | LOW. Distinguish a projected
  rating for a pending mitigation from the risk remaining after deployment.

- **Reviewed:** Date the risk was last reviewed (`YYYY-MM-DD`).

## Register

Sort by severity (critical first), then by residual risk. Retire a risk by
moving it to [Retired risks](#retired-risks) with the date and reason.

| Ref | Risk                    | Type     | Details                 | Probability | Impact   | Severity | Mitigation                        | Status  | Residual risk | Reviewed   |
| --- | ----------------------- | -------- | ----------------------- | ----------- | -------- | -------- | --------------------------------- | ------- | ------------- | ---------- |
| TA1 | Unverified Stripe webhook signatures | SPOOFING | Stripe webhook handler in `acme/payments-service` accepts payment-status updates without verifying the `Stripe-Signature` header, so a forged callback could mark an unpaid order as paid | LIKELY | CRITICAL | HIGH | Verify the Stripe webhook signature (HMAC over the raw body against the endpoint signing secret) before acting on any event; see [workshop report](./2026-06-15-acme-payment-flow/) | PENDING | LOW (projected) | 2026-06-15 |
| TA2 | Indefinite retention of raw webhook payloads | DISCLOSURE | Payment event store retains full Stripe webhook payloads, including card-network response fields, with no redaction or retention limit | POSSIBLE | SEVERE | MEDIUM | Redact card-network fields before persistence; see [workshop report](./2026-06-15-acme-payment-flow/) | PENDING | LOW (projected) | 2026-06-15 |

## Retired risks

Risks that no longer apply. The threat has been designed out, the component
removed, or the risk fully mitigated with negligible residual risk.

| Ref | Risk | Type | Retired | Reason |
| --- | ---- | ---- | ------- | ------ |
