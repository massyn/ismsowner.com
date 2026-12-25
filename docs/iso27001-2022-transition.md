# ISO 27001:2022 Transition Guide

The transition from ISO 27001:2013 to ISO 27001:2022 closed on **31 October 2025**. Certificates issued against the 2013 version are no longer valid. Use this guide if you're moving an old ISMS to the current version, or if you learned the 2013 version and want to know what changed.

## If you missed the deadline

You can't rely on a 2013 certificate any more. Ask your certification body what it needs to certify you against the 2022 version, and expect something close to a new initial certification audit. The [steps below](#move-a-2013-isms-to-2022) get you ready for it.

## What changed

The biggest change is to Annex A, the list of reference controls.

| | ISO 27001:2013 | ISO 27001:2022 |
|---|---|---|
| Grouping | 14 categories | 4 themes |
| Controls | 114 | 93 |

| Theme | Controls | Covers, for example |
|---|---|---|
| A.5 Organisational | 37 | Policies, suppliers, incidents, continuity |
| A.6 People | 8 | Screening, employment terms, awareness, disciplinary process |
| A.7 Physical | 14 | Secure areas, equipment, storage media |
| A.8 Technological | 34 | Access, malware, cryptography, networks, development |

The count dropped mostly because controls were merged.

The management system clauses (4 to 10) had smaller edits, including a new clause 6.3 on planning changes. An [amendment in 2024](https://webstore.iec.ch/publication/92579) also asks you to consider whether climate change is relevant to your ISMS (clauses 4.1 and 4.2).

### The 11 new controls

| Control | Name |
|---|---|
| A.5.7 | Threat intelligence |
| A.5.23 | Information security for use of cloud services |
| A.5.30 | ICT readiness for business continuity |
| A.7.4 | Physical security monitoring |
| A.8.9 | Configuration management |
| A.8.10 | Information deletion |
| A.8.11 | Data masking |
| A.8.12 | Data leakage prevention |
| A.8.16 | Monitoring activities |
| A.8.23 | Web filtering |
| A.8.28 | Secure coding |

### Mapping examples

| ISO 27001:2013 | ISO 27001:2022 | Change |
|---|---|---|
| A.6.1.1 Information security roles and responsibilities | A.5.2 Information security roles and responsibilities | Moved |
| A.12.2.1 Controls against malware | A.8.7 Protection against malware | Moved and renamed |
| A.9.2.2 User access provisioning, A.9.2.5 Review of user access rights and A.9.2.6 Removal or adjustment of access rights | A.5.18 Access rights | Merged |
| None | A.8.28 Secure coding | New |

ISO 27002:2022 includes tables that map the old and new controls in both directions. You'll find it in [ISMS ISO Standards: summarised list](isms-iso-standards-summarised-list.md).

## Move a 2013 ISMS to 2022

1. Run a gap analysis of your current ISMS against the 2022 clauses and controls.
2. Map each 2013 control you use to its 2022 equivalent.
3. Revisit your [risk assessment](risk-assessment.md) to see whether the new controls treat any of your risks.
4. Update your [Statement of Applicability](statement-of-applicability.md), policies and procedures.
5. Implement the controls you've selected, and train the people who run them.
6. Run an [internal audit](internal-audit.md) against the 2022 version.
7. Hold a [management review](management-review.md) to confirm you're ready.
8. Book the external audit with your certification body.

## Where it gets tricky

Merged controls are the usual trap. One 2022 control may replace several procedures and several pieces of evidence, so check that nothing falls through when you combine them. The new technical controls, such as data masking and data leakage prevention, may need tools or skills you don't have yet. Start your gap analysis there.

The effort is worth it. Four themes are much easier to work with than 14 categories, and the new controls deal with things like cloud services that the 2013 list didn't name.
