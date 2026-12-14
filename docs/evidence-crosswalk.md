# Evidence crosswalk — one artefact, two frameworks

Worked examples of evidence that satisfies an ISO/IEC 27001 Annex A control and a SOC 2 criterion at
the same time, and the places where it does not.

---

## Example 1 — Quarterly user access review

**ISO 27001 Annex A:** A.5.18 Access rights, supported by A.5.15 and A.5.16
**SOC 2:** CC6.3 primarily, CC6.2 secondarily

### The artefact

A completed review cycle: the extracted population of accounts and entitlements, the reviewer
assigned to each system, the reviewer's decision per account, the tickets raised for revocations,
and dated confirmation that each revocation was carried out.

### What each auditor looks for

| | ISO 27001 certification audit | SOC 2 Type II |
|---|---|---|
| Design | A documented process exists and reflects practice | Same |
| Frequency | Defined and followed | Defined and followed |
| Evidence | A sample of cycles across the audit period | **Every cycle in the testing window** |
| Completeness | Review covers in-scope systems | **Population completeness must itself be evidenced** |
| Follow-through | Revocations were actioned | Revocations actioned **within the stated SLA**, with the date proving it |

### Where ISO evidence falls short

Two things trip teams up.

**Population completeness.** A service auditor will ask how you know the extracted account list was
complete. A screenshot of a user list is not enough; the extraction method has to be demonstrable
and repeatable. ISO auditors ask this less often.

**Every cycle, not a sample.** If the review is quarterly and the testing window is twelve months,
all four cycles are tested. One missed quarter is an exception in the report. ISO surveillance
sampling is more forgiving.

**Practical consequence:** keep the raw extract, the extraction query or export settings, and the
dated closure evidence for every cycle — not just the summary sign-off sheet.

---

## Example 2 — Incident response

**ISO 27001 Annex A:** A.5.24, A.5.25, A.5.26, A.5.27
**SOC 2:** CC7.3, CC7.4, CC7.5, and CC4.2 for the lessons-learned loop

### The artefact

The incident response plan, plus the incident records themselves: detection time, triage decision
and the reasoning behind it, severity assignment, containment actions, escalation points,
resolution, and the post-incident review.

### Where the two frameworks diverge

ISO 27001 separates the lifecycle into four controls — preparation, assessment and decision,
response, and learning. SOC 2 runs the same ground across CC7.3 to CC7.5 but adds a monitoring
dimension in CC7.1 and CC7.2 that Annex A places in A.8.15 and A.8.16.

**The thing SOC 2 wants that ISO does not stress:** evidence that the process ran when **nothing
happened**. A quiet quarter still needs evidence that monitoring was operating and that events were
being assessed. An empty incident log is not evidence of a working control; the triage records
behind it are.

**Practical consequence:** keep the triage decisions for events that were closed as false positives
or benign. Under ISO these feel like noise. Under SOC 2 they are the population that proves CC7.3
operated.

---

## Example 3 — Vendor and third-party risk

**ISO 27001 Annex A:** A.5.19, A.5.20, A.5.21, A.5.22
**SOC 2:** CC9.2, with CC3.2 for the risk identification half

### The artefact

Vendor inventory with risk tiering, the assessment performed before onboarding, the executed
contract with its security clauses, and the annual reassessment.

### The one that catches people out

SOC 2 formalises **subservice organisations** in a way ISO 27001 does not. If a vendor performs
part of the service being reported on, the report must state whether the carve-out or inclusive
method is used, and carve-out brings **complementary subservice organisation controls** into the
report.

There is a second asymmetry. When a vendor hands over its own SOC 2 report, the reviewer must read
the **complementary user entity controls** and confirm the organisation actually operates them. A
vendor file containing a SOC 2 report that nobody read against the CUECs satisfies neither
framework properly, though ISO is less likely to catch it.

**Practical consequence:** record, per vendor, which CUECs were identified and which internal
control answers each one. That record has no ISO equivalent and has to be built.

---

## Example 4 — Business continuity

**ISO 27001 Annex A:** A.5.29, A.5.30
**SOC 2:** A1.2 and A1.3, plus CC9.1 — **only if the Availability category is in scope**

This is the clearest illustration of a structural difference: in ISO 27001 these controls are part
of Annex A and are considered in every ISMS. In SOC 2, availability is an **optional category**. If
the engagement covers Security only, this evidence is not tested at all.

**Practical consequence:** do not assume the BCP work carries over. Check which Trust Services
Categories are in scope before mapping any of it.

---

## Where SOC 2 asks for something Annex A does not reach

These need to be built rather than mapped. The requirement usually exists in an ISO-certified
organisation, but it sits in the management-system clauses rather than in Annex A.

| SOC 2 area | Where it actually lives in ISO 27001 | What has to be produced |
|---|---|---|
| CC1.1 integrity and ethical values | Clause 5.1, plus the code of conduct | Code of conduct with acknowledgements, ethics reporting channel |
| CC1.2 board oversight | Clause 5.1 and clause 9.3 | Board or steering committee minutes showing security oversight |
| CC1.4 competence | Clause 7.2 | Role competency definitions, training records, background screening |
| CC1.5 accountability | Clause 5.3 | Performance objectives tied to security responsibilities |
| CC3.3 fraud risk | Not addressed in Annex A | Explicit fraud risk assessment |
| CC4.2 deficiency communication | Clauses 9.3 and 10.1 | Evidence that deficiencies reached management and were tracked |
| Commitments and system description | Not addressed | The system description — a SOC 2 artefact with no ISO equivalent |

The last row is the largest single piece of new work in a first SOC 2 engagement and has no Annex A
counterpart at all.

---

## A note on what none of this establishes

Everything above concerns **design**: the control exists, it addresses the subject matter, and an
artefact demonstrates it.

A SOC 2 Type II report is about **operating effectiveness across a period**. A control that is
well designed and ran twice in a twelve-month window will still produce an exception. No crosswalk
can shorten that; only running the control consistently can.
