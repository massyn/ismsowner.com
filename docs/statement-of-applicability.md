# Statement of Applicability

The Statement of Applicability (SoA) is the list of controls your ISMS needs, and why. This page is for whoever has to write it, usually after a first [risk assessment](risk-assessment.md).

## What the standard asks for

The SoA comes out of risk treatment. Clause 6.1.3 d) of ISO 27001:2022 requires a Statement of Applicability that contains:

* the necessary controls (see 6.1.3 b) and c))
* the justification for including them
* whether they are implemented or not
* the justification for excluding any Annex A controls

The standard clearly expects you to build this document, but it isn't obvious why. Read all of 6.1.3 to get a sense of what the authors had in mind. So let's backtrack a bit.

## What is Annex A?

Annex A is a list of 93 controls at the back of ISO 27001:2022. It isn't meant to be an exhaustive list, and you can add controls from elsewhere, but it takes up a large part of the document. These are the controls you'd expect most security programs to have in place.

The controls are grouped like this:

| Group | Theme | Controls |
|--|--|--|
| A.5 | Organisational | 37 |
| A.6 | People | 8 |
| A.7 | Physical | 14 |
| A.8 | Technological | 34 |

The 2013 edition had 114 controls in 14 categories. The transition period to the 2022 edition ended on 31 October 2025, so an SoA built on the 2013 controls is out of date.

## Why bother?

Clause 6.1.3 c) says to compare the controls you chose against Annex A, to check you haven't left out anything necessary. That's where "applicability" comes in. You compare your risks against the Annex A controls and justify why each one is or isn't required.

The value is that writing it makes you check that the controls you picked actually reduce risk.

## Completing the SoA

As the ISMS Lead, map the risks from your risk assessment and treatment to the relevant Annex A controls. Record the risk numbers against each control, say whether it's included and implemented, and justify the decision.

Every control in Annex A needs a justification, whether it's in or out. As a general rule there should only be a handful of exclusions. If you have lots, you probably have a gap in your risk treatment and should go back to it.

## Sample SoA

I've filled in two rows below as examples. The sample shows only a few of the A.5 controls, so use the full Annex A from the standard when you build your own.

|**Ref**|**Control Title**|**Related Risks**|**Included / Excluded**|**Implemented**|**Justification**|
|--|--|--|--|--|--|
|**A.5 - Organisational controls**||||||
|A.5.1|Policies for information security|Risk001, Risk002|Included|Yes|Key requirement of the ISMS|
|A.5.2|Information security roles and responsibilities|||||
|A.5.3|Segregation of duties|||||
|A.5.7|Threat intelligence|||||
|A.5.23|Information security for use of cloud services|||||
|**A.6 - People controls**||||||
|A.6.1|Screening|||||
|A.6.2|Terms and conditions of employment|||||
|A.6.3|Information security awareness, education and training|||||
|A.6.4|Disciplinary process|||||
|A.6.5|Responsibilities after termination or change of employment|||||
|A.6.6|Confidentiality or non-disclosure agreements|||||
|A.6.7|Remote working||Excluded|No|No remote working is allowed within our organisation, so the control is out of scope.|
|A.6.8|Information security event reporting|||||
|**A.7 - Physical controls**||||||
|A.7.1|Physical security perimeters|||||
|A.7.2|Physical entry|||||
|A.7.3|Securing offices, rooms and facilities|||||
|A.7.4|Physical security monitoring|||||
|A.7.5|Protecting against physical and environmental threats|||||
|A.7.6|Working in secure areas|||||
|A.7.7|Clear desk and clear screen|||||
|A.7.8|Equipment siting and protection|||||
|A.7.9|Security of assets off-premises|||||
|A.7.10|Storage media|||||
|A.7.11|Supporting utilities|||||
|A.7.12|Cabling security|||||
|A.7.13|Equipment maintenance|||||
|A.7.14|Secure disposal or re-use of equipment|||||
|**A.8 - Technological controls**||||||
|A.8.1|User endpoint devices|||||
|A.8.2|Privileged access rights|||||
|A.8.3|Information access restriction|||||
|A.8.4|Access to source code|||||
|A.8.5|Secure authentication|||||
|A.8.6|Capacity management|||||
|A.8.7|Protection against malware|||||
|A.8.8|Management of technical vulnerabilities|||||
|A.8.9|Configuration management|||||
|A.8.10|Information deletion|||||
|A.8.11|Data masking|||||
|A.8.12|Data leakage prevention|||||
|A.8.13|Information backup|||||
|A.8.14|Redundancy of information processing facilities|||||
|A.8.15|Logging|||||
|A.8.16|Monitoring activities|||||
|A.8.17|Clock synchronisation|||||
|A.8.18|Use of privileged utility programs|||||
|A.8.19|Installation of software on operational systems|||||
|A.8.20|Networks security|||||
|A.8.21|Security of network services|||||
|A.8.22|Segregation of networks|||||
|A.8.23|Web filtering|||||
|A.8.24|Use of cryptography|||||
|A.8.25|Secure development life cycle|||||
|A.8.26|Application security requirements|||||
|A.8.27|Secure system architecture and engineering principles|||||
|A.8.28|Secure coding|||||
|A.8.29|Security testing in development and acceptance|||||
|A.8.30|Outsourced development|||||
|A.8.31|Separation of development, test and production environments|||||
|A.8.32|Change management|||||
|A.8.33|Test information|||||
|A.8.34|Protection of information systems during audit testing|||||
