# Methodology

How each mapping in this crosswalk was decided, and where it should not be trusted.

---

## 1. Direction of the mapping

The mapping runs **from ISO/IEC 27001:2022 Annex A to the SOC 2 Common Criteria**, one row per
Annex A control.

This direction was chosen deliberately. Annex A is a closed set of 93 controls, so the mapping has
a definite end. The SOC 2 criteria are objectives rather than controls, and several Annex A
controls contribute to the same criterion — a reverse mapping would therefore be
one-to-many in a way that is harder to keep complete.

A consequence worth stating plainly: **this crosswalk cannot show SOC 2 coverage gaps.** A criterion
that no Annex A control reaches simply does not appear. `docs/evidence-crosswalk.md` notes the main
areas where SOC 2 asks for something ISO 27001 does not.

---

## 2. Strength ratings

Each row carries one of three ratings. The rating describes **how much of the SOC 2 criterion the
Annex A control covers**, not how important the control is.

| Rating | Meaning | Practical test |
|---|---|---|
| `direct` | The control substantially satisfies the criterion. | Evidence produced for the ISO control would, on its own, be a reasonable starting artefact for the SOC 2 criterion. |
| `partial` | The control satisfies part of the criterion; more is needed. | The auditor would accept the artefact but ask for additional evidence to close the criterion. |
| `supporting` | The control contributes context but does not satisfy the criterion. | The artefact would be referenced, not relied on. |

Ratings are conservative by design. Where the reading was genuinely ambiguous, the lower rating was
chosen. Over-claiming coverage is the failure mode that costs a real audit the most time.

---

## 3. The structural difference that drives most of the mapping

The two frameworks are built on different foundations, and most of the friction in this crosswalk
comes from one difference.

**SOC 2 is built on COSO.** Criteria CC1 through CC5 are the five COSO components — control
environment, communication, risk assessment, monitoring, control activities. They are about
*governance of the organisation*: who is accountable, how competence is maintained, how the board
oversees management, how deficiencies are escalated.

**ISO 27001 puts that material in the management-system clauses, not in Annex A.** Leadership
(clause 5), competence and awareness (clause 7), internal audit and management review (clause 9),
and nonconformity handling (clause 10) are where an ISO auditor looks for governance.

So a crosswalk built from Annex A alone will look thin against CC1–CC5. That is an artefact of
where the requirements sit, not a real gap in a certified ISMS. Rows that reach CC1–CC5 are mostly
rated `supporting` for this reason, and the `notes` column names the ISO clause that actually
carries the weight.

**CC6 through CC9 are the opposite.** Logical and physical access, system operations, change
management and risk mitigation map densely and often `direct` onto Annex A, because both frameworks
are describing the same operational controls.

---

## 4. What a `direct` rating does not mean

A `direct` rating means the subject matter aligns. It does **not** mean:

- that the evidence is in the format a service auditor expects;
- that the testing period is adequate — SOC 2 Type II tests operating effectiveness across a window,
  typically three to twelve months, whereas an ISO surveillance audit samples differently;
- that the population and sampling approach will satisfy the service auditor;
- that the control is designed to the level of precision SOC 2 requires.

Design alignment is the easy half. Operating effectiveness over a defined period is the half that
decides a Type II report, and no crosswalk can establish it.

---

## 5. Sources used

Only the publicly available **structure** of the two frameworks: the Annex A control identifiers and
their topic labels, and the Trust Services Criteria identifiers and their organisation into CC1–CC9
plus the additional categories.

No normative text from either publication was consulted or reproduced in building this repository.
Where a mapping decision needed the detail of a requirement, the reasoning is written out in the
`notes` column in plain language rather than quoted.

Nothing in this repository derives from any employer's confidential material, client data, audit
working papers, or internal documentation.

---

## 6. Known limitations

1. **One practitioner's reading.** No auditor has reviewed these mappings.
2. **TSC version.** Built against the 2017 Trust Services Criteria with the 2022 points of focus.
   Check the current AICPA release before relying on it.
3. **No sector overlay.** HIPAA, PCI DSS and HITRUST frequently ride on top of a SOC 2 programme in
   regulated sectors. None of that is reflected here.
4. **Availability and Confidentiality only.** Of the additional TSC categories, only A and C are
   mapped. Processing Integrity and Privacy are out of scope for this version.
5. **No Trust Services Category selection logic.** Which categories belong in scope is a business
   decision made per engagement and is not addressed.

---

## 7. How to contribute

Open an issue if a mapping looks wrong. The most useful form is:

> Row `A.5.x` — rated `direct` against `CC6.y`. I think it is `partial`, because [reason].

Disagreement is the point. A crosswalk that nobody has argued with has not been tested.
