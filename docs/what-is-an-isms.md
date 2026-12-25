# What is an Information Security Management System (ISMS)?

Maybe you want to learn more about ISMS, or you've been asked to create one for your organisation and have no idea what the term means. By the end of this article, when someone asks you "What is an information security management system?", you'll be able to steer them in the right direction.

It's a massive subject and often daunting, so this is the high-level view. You can go further into each topic from here.

## What ISMS means

ISMS stands for Information Security Management System. I'd describe it as a well-documented set of controls that shows how you are managing risks within your environment.

An effective ISMS protects the [confidentiality, integrity and availability](what-is-the-cia-in-the-isms.md) of your organisation's information and assets.

## ISO 27001 and ISO 27002

You've probably heard of ISO 27001. It has a companion, ISO 27002, and the two work hand in hand.

| Standard | What it gives you |
|----------|-------------------|
| ISO/IEC 27001:2022 | The requirements for an ISMS. This is what you get certified against. Annex A lists the controls |
| ISO/IEC 27002:2022 | Guidance on those 93 controls, grouped as Organisational, People, Physical and Technological |

There are more than a dozen other ISO standards related to an ISMS. See [ISMS ISO Standards: summarised list](isms-iso-standards-summarised-list.md).

You can build an ISMS to the requirements of ISO 27001 without ever becoming certified. If you do want the certificate, and the assurance that comes with it, an independent external auditor from a certification body has to assess your ISMS.

## Risks and controls

Risks and controls are the two cornerstones of an ISMS.

### Risks

Risks are the things that may harm your business if they happen. This is wider than attackers on the internet. It includes someone making an unapproved technical change to a production system, or backup tapes being thrown out without the data being wiped.

If you haven't captured a risk, you're likely to miss dealing with it. Once you have your list, you work out how to treat each one. [Risk Assessment](risk-assessment.md) covers this in detail.

### Controls

Controls are how you manage those risks. They document the steps you're going to take so that each risk is brought to a level your organisation accepts.

| Risk | Control |
|------|---------|
| Unapproved technical changes to production | A formal change management process |
| Old backup tapes leaving without being wiped | An asset disposal process that protects the data on them |

## Metrics and measures

You know your risks and you've put controls in place, so the job's done, right? Not so fast. You need to measure.

A business doesn't know if it's profitable without running reports. In the same way, you don't know if your ISMS is effective unless you measure the results.

Say one of your controls is to patch all Microsoft Windows servers every month. Your metric might be a snapshot of all Windows servers on the last day of the month, confirming the patching has been done. That's a proactive metric: it measures what you're doing.

Phishing is one of the biggest ways attackers get into networks. Counting the phishing incidents in your organisation is a reactive metric: it measures the result.

A mix of both usually gives the best picture. See [Measures and Metrics](measures-and-metrics.md).

## The ISMS cycle

The Plan, Do, Check, Act model brings these pieces together. You're likely already doing something like it elsewhere in your business.

```mermaid
flowchart LR
    Plan --> Do --> Check --> Act --> Plan
```

| Step | What you do |
|------|-------------|
| Plan | Document what you are going to do in your ISMS |
| Do | Carry out the activities you documented |
| Check | Review your metrics, assets and risks. Are the activities delivering the results you want? |
| Act | Decide what needs to change in your ISMS, then go around again |

You're never "finished" with your ISMS. It's a living, breathing system.

If you've read this far, you probably understand how an ISMS operates better than most people in your organisation.

If any of the terms here are new to you, check the [list of ISMS definitions](isms-list-of-definitions.md).
