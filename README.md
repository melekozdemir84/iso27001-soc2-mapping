# ISO/IEC 27001:2022 Annex A → SOC 2 Common Criteria Mapping

A practitioner's control crosswalk between **ISO/IEC 27001:2022 Annex A** (93 controls) and the
**AICPA SOC 2 Trust Services Criteria** (2017 TSC, Common Criteria CC1–CC9 plus Availability and
Confidentiality).

The goal is practical, not academic: if an organisation already runs an ISO 27001 ISMS, which SOC 2
criteria does each Annex A control already help satisfy, and what single piece of evidence can be
used for both audits?

---

## Why this exists

Organisations that hold ISO 27001 are frequently asked for a SOC 2 report by a customer, and vice
versa. The two frameworks overlap heavily but are structured differently: ISO 27001 organises
controls by subject (organisational, people, physical, technological), while SOC 2 organises
criteria by COSO component and control objective.

Teams end up collecting the same evidence twice. This crosswalk is an attempt to make the overlap
explicit so that evidence collected once can be mapped to both.

---

## What is in this repository

| Path | Contents |
|---|---|
| `mappings/iso27001-2022-annexA-to-soc2-cc.csv` | The crosswalk. One row per Annex A control. |
| `docs/soc2-criteria-reference.md` | Lookup list of the SOC 2 criteria identifiers, used when filling in the mapping. |
| `docs/methodology.md` | How each mapping was decided, confidence levels, and known limitations. |
| `docs/evidence-crosswalk.md` | Worked examples: one artefact, two frameworks. |

---

## How to read the mapping

Each row carries:

- **`iso_control`** — the Annex A control identifier (for example `A.5.15`)
- **`iso_topic`** — a short topic label for that control, used as an identifier only
- **`iso_theme`** — Organizational, People, Physical, or Technological
- **`soc2_primary`** — the Common Criteria the control most directly supports
- **`soc2_secondary`** — further criteria the control contributes to
- **`strength`** — `direct`, `partial`, or `supporting` (see `docs/methodology.md`)
- **`shared_evidence`** — the artefact that typically satisfies both frameworks
- **`notes`** — where the two frameworks genuinely diverge

---

## Scope and status

| Annex A theme | Controls | Status |
|---|---|---|
| A.5 Organizational | 37 | Mapped |
| A.6 People | 8 | Scaffolded, not yet mapped |
| A.7 Physical | 14 | Scaffolded, not yet mapped |
| A.8 Technological | 34 | Scaffolded, not yet mapped |

Rows that are scaffolded carry the control identifier and topic label with empty mapping columns.

---

## Copyright and what this repository does **not** contain

This repository contains **no text from either standard**.

- **ISO/IEC 27001:2022** is a copyrighted publication of ISO and IEC and must be purchased from ISO
  or a national standards body. This repository uses Annex A **control identifiers and short topic
  labels for reference only**. The normative control text, implementation guidance, and any other
  wording from the standard are not reproduced here, in whole or in part.
- **SOC 2 Trust Services Criteria** are published by the AICPA. This repository uses **criteria
  identifiers only** (`CC6.1`, `CC7.2`, and so on). The criteria text and points of focus are not
  reproduced.

To use this crosswalk you need your own licensed copy of ISO/IEC 27001:2022 and the current AICPA
Trust Services Criteria. This is a navigation aid that sits alongside those documents; it is not a
substitute for them.

---

## Disclaimer

This is an independent personal project. It is **not** audit advice, and it carries no endorsement
from ISO, IEC, the AICPA, or any employer.

Mappings are one practitioner's reading. A certification body, an external auditor, or a service
auditor may reach different conclusions, and the authoritative view in any engagement is theirs.
Nothing here is derived from any employer's confidential material, client data, or internal
documentation; every mapping is reasoned from the publicly available structure of the two
frameworks.

Corrections and disagreements are welcome — open an issue.

---

## Licence

The mapping content in this repository is released under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The underlying standards remain the
property of their respective publishers.

---

## Author

Melek Ozdemir — Cybersecurity Analyst (Security Operations · GRC)
CompTIA Security+ · ISO/IEC 27001 ISMS · ISO 31000 Risk Management · ISO/IEC 42001
