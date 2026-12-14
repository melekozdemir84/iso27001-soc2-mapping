# SOC 2 criteria reference

A lookup list of the Trust Services Criteria identifiers, with short plain-language labels written
for this repository. These are **not** the AICPA criteria text — they are one-line reminders of what
each criterion is about, so that the mapping file can be filled in without the official document
open on every row.

Use the official AICPA Trust Services Criteria for anything authoritative.

---

## CC1 — Control Environment (COSO 1)

| ID | What it is about |
|---|---|
| CC1.1 | Integrity and ethical values are demonstrated and enforced |
| CC1.2 | Board or equivalent provides independent oversight of internal control |
| CC1.3 | Management establishes structures, reporting lines, authority and responsibility |
| CC1.4 | Commitment to attracting, developing and retaining competent people |
| CC1.5 | Individuals are held accountable for their internal control responsibilities |

## CC2 — Communication and Information (COSO 2)

| ID | What it is about |
|---|---|
| CC2.1 | Relevant, quality information is obtained or generated to support internal control |
| CC2.2 | Objectives and responsibilities are communicated internally |
| CC2.3 | Matters affecting internal control are communicated to external parties |

## CC3 — Risk Assessment (COSO 3)

| ID | What it is about |
|---|---|
| CC3.1 | Objectives are specified clearly enough that risks can be identified against them |
| CC3.2 | Risks to those objectives are identified and analysed |
| CC3.3 | Potential for fraud is explicitly considered |
| CC3.4 | Changes that could significantly affect the system are identified and assessed |

## CC4 — Monitoring Activities (COSO 4)

| ID | What it is about |
|---|---|
| CC4.1 | Ongoing and separate evaluations are selected, developed and performed |
| CC4.2 | Deficiencies are evaluated, communicated and tracked to correction |

## CC5 — Control Activities (COSO 5)

| ID | What it is about |
|---|---|
| CC5.1 | Control activities are selected and developed to mitigate identified risk |
| CC5.2 | General controls over technology are selected and developed |
| CC5.3 | Control activities are deployed through policies and procedures |

## CC6 — Logical and Physical Access Controls

| ID | What it is about |
|---|---|
| CC6.1 | Logical access security over infrastructure, software and protected information assets |
| CC6.2 | New internal and external users are registered and authorised before access is granted |
| CC6.3 | Access is authorised, modified and removed based on roles and least privilege |
| CC6.4 | Physical access to facilities and protected assets is restricted |
| CC6.5 | Physical assets containing protected information are disposed of securely |
| CC6.6 | Logical access measures protect against threats from outside the system boundary |
| CC6.7 | Transmission, movement and removal of information is restricted and protected |
| CC6.8 | Unauthorised or malicious software is prevented or detected |

## CC7 — System Operations

| ID | What it is about |
|---|---|
| CC7.1 | Configuration standards are maintained and vulnerabilities are detected |
| CC7.2 | System components are monitored for anomalies indicating malicious acts, errors or failures |
| CC7.3 | Security events are evaluated to decide whether they are incidents |
| CC7.4 | Identified incidents are responded to |
| CC7.5 | Recovery from identified incidents |

## CC8 — Change Management

| ID | What it is about |
|---|---|
| CC8.1 | Changes are authorised, designed, tested, approved, documented and implemented |

## CC9 — Risk Mitigation

| ID | What it is about |
|---|---|
| CC9.1 | Risk mitigation activities for business disruptions are identified and developed |
| CC9.2 | Risks arising from vendors and business partners are assessed and managed |

---

## Additional categories (only if in scope for the engagement)

### A — Availability

| ID | What it is about |
|---|---|
| A1.1 | Current processing capacity and use are monitored; capacity is managed to meet objectives |
| A1.2 | Environmental protections, backup processes and recovery infrastructure are in place |
| A1.3 | Recovery plan procedures are tested |

### C — Confidentiality

| ID | What it is about |
|---|---|
| C1.1 | Confidential information is identified and maintained as confidential |
| C1.2 | Confidential information is disposed of when no longer needed |

### Not mapped in this version

**PI — Processing Integrity** (PI1.1–PI1.5) and **P — Privacy** (P1–P8) are out of scope for this
version of the crosswalk. See `methodology.md`.

---

## Which criteria the remaining Annex A themes usually land on

A starting hypothesis for each unmapped theme, to be tested row by row rather than applied blindly.

### A.6 People controls (8 rows)

Most rows reach **CC1.4** (competence) and **CC1.5** (accountability), with a few going to
**CC6.2** / **CC6.3** where the control is about access at joining and leaving, and **CC2.2** where
it is about communicating responsibilities. Expect several `partial` ratings: ISO places much of
this material in clause 7.2 rather than Annex A.

Watch for: the awareness-training control, which is one of the few genuinely `direct` rows in CC1,
and the event-reporting control, which belongs with CC7.3 rather than with CC1.

### A.7 Physical controls (14 rows)

Nearly all of these land on **CC6.4** (physical access) and **CC6.5** (secure disposal). A small
number reach **A1.2** where the control is about environmental protection or supporting utilities —
and those only count if the Availability category is in scope.

This is the fastest theme to complete. It is also the one where a cloud-hosted organisation will
often record the control as inherited from the hosting provider, which is a note worth writing in
the `notes` column.

### A.8 Technological controls (34 rows)

The densest theme and the one that carries the most `direct` ratings.

- Access and identity controls → **CC6.1**, **CC6.2**, **CC6.3**
- Malware, endpoint and boundary protection → **CC6.6**, **CC6.8**
- Logging and monitoring → **CC7.1**, **CC7.2**
- Vulnerability and configuration management → **CC7.1**
- Backup, redundancy and capacity → **A1.1**, **A1.2**, **A1.3**
- Everything in the development and change group → **CC8.1**, with **CC5.2** for general IT controls
- Cryptography, data masking, leakage prevention, deletion → **CC6.7**, **C1.1**, **C1.2**
