# Risk rating

Rate each threat by its **likelihood** and the **impact** if it occurs.
Combine the ratings to determine **severity**, which sets the order of
risks in the [register](../risks/REGISTER.md).

Use the same scale and time horizon across assessments so readers can
compare risks. The scales below follow the register's fields and
[TS-54](https://kieranpotts.com/standards/054).

## Likelihood (probability)

How likely is the threat to be realized?

| Level | Meaning |
| ----- | ------- |
| Probable | Expected to occur; little or nothing stands in the way. |
| Likely | More likely than not over the system's lifetime. |
| Possible | Could occur; requires some conditions to align. |
| Unlikely | Would require unusual circumstances or effort. |
| Rare | Theoretically possible but highly improbable. |

## Impact

How bad is a successful attack – across financial, reputational, regulatory, and
operational dimensions?

| Level | Meaning |
| ----- | ------- |
| Catastrophic | Existential or systemic harm; regulatory breach; mass data loss. |
| Critical | Severe harm to users or business; significant breach. |
| Severe | Meaningful harm; recoverable but costly. |
| Marginal | Limited, contained harm. |
| Negligible | Minimal or no material harm. |

## Severity

Use the same scoring rules for every assessment. Document how each
combination of likelihood and impact maps to a severity. For example,
the [payment flow workshop](../risks/2026-06-15-acme-payment-flow/)
rated a likely threat with critical impact as high severity.

Use the following table to interpret the resulting severity.

| Severity | Interpretation |
| -------- | -------------- |
| Critical | Address immediately; do not ship without a mitigation or an explicit, signed-off acceptance. |
| High | Address soon; plan mitigation into the current or next cycle. |
| Medium | Track and mitigate opportunistically. |
| Low | Accept, monitor, or fix if cheap. |

Record the likelihood, impact, and resulting severity in both the workshop
report's threat assessment table and – for risks worth tracking – the
[register](../risks/REGISTER.md).

## Residual risk

Reassess the risk after the mitigation takes effect. Record the severity
that remains and the review date in the register. If you estimate the
effect of a planned mitigation, label the estimate as projected. Keep the
current rating until you can verify the change.
