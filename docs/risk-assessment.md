# Introduction to ISMS Risk Assessments

The risk assessment is at the heart of your Information Security Management System (ISMS). Done well, it helps you set priorities and make decisions. When there is too much going on and your organisation is overwhelmed with issues, it shows you where to focus.

This guide is for whoever has to run that assessment. It walks through a practical way to do it, from scope to control monitoring. For risk management in general, have a look at ISO 31000.

## Run it as a workshop

The most effective way to run an ISMS risk assessment is to facilitate a risk workshop. Depending on the size and complexity of your organisation, it could take one day or several. Book a meeting room, organise lunch, invite your stakeholders, and get plenty of Post-it notes and pens. The workshop should be interactive.

If you can't meet in person, run it online over Zoom, Cisco Webex, Microsoft Teams or whatever you already use.

## Settle the scope first

By the time you're thinking about a risk assessment, you should already have thought about your scope. An ISMS must have a scope that defines the boundaries of where you focus your effort. If your ISMS covers your call centre operations, there is no point assessing risks for the accounting department.

When in doubt, ask. Involve your senior stakeholders (CEO, CFO, CIO, CISO) and agree the boundaries of the ISMS and the risk assessment. Often it's obvious from the operation you are delivering.

For the call centre, the scope may be a single call centre building, its 100 employees, and the solutions they use and rely on.

## Invite the right people

Because the ISMS may be run mainly by the IT team, you might assume the IT team is who you need. You'd be right, but only partly.

IT may carry out the IT operations, but they don't own the risk. ISMS risks are owned by the business, because it's the business's systems that may be affected. The IT team looks at the technical side of a solution and doesn't always see the impact it has.

How well placed is an IT team to understand what happens if a taxation solution is unavailable for two days? They may know that Finance can't lodge tax information with the government, but what does that really mean? Are there financial penalties if the deadline is missed? Most IT people would have no clue, because it's not their area. Your Finance and Legal teams can answer that.

Make sure you invite people who can speak to the consequences of a risk occurring.

## The workshop

The big day has arrived. Your stakeholders are seated around an oversized meeting room table with a stack of brightly coloured Post-it notes and a pen in front of each of them. A pot of fresh coffee sits off to the side (only a strong suggestion, coffee is not mandated by ISO 27001... yet).

Open with an introduction that gets everyone on the same page. Explain the outcome you're after and encourage people to take part, because every stakeholder brings a different view of risk.

### Identify the risks

Ask participants to write down on Post-it notes what they think could go wrong. Each note should have:

* Their name (in case you need to clarify what they wrote)
* What could go wrong
* What the consequence would be

Ask for three to six notes each. It isn't a hard rule, and more or fewer is fine. The point is to start finding the kinds of issues your organisation might face.

There are no wrong answers when it comes to risk. If there is the slightest chance of something happening, write it down. And don't accept "That will never happen to us". It just hasn't happened yet.

### Analyse the risks

Pin the notes on a board. You'll soon see similar themes, so group them together. Malware on your servers and malware on your printers are the same risk affecting different assets.

While grouping, watch out for control failures dressed up as risks. Say you run a backup solution for your servers, and the team raises the risk that if the backup fails, you can't restore. It looks valid, but it isn't. The risk is loss of data due to hardware failure, and the backup is the control. A backup that stopped working is a control failure. As the facilitator, it's your job to coach people on the difference.

You should end up with a list of risks drawn from the notes.

### Evaluate the consequences

By now you have a board full of Post-it notes (half of them slowly peeling off and falling on the floor, as Post-it notes always seem to). You should have a good sense of where the issues are. Next, work out how bad each one is.

The consequence is the impact the risk would have if it happened. Keep the [CIA triad](what-is-the-cia-in-the-isms.md) (confidentiality, integrity, availability) in mind, and ask: without any controls, how bad would this be? A simple three-point scale works. Add more levels if three isn't enough.

| Score | Consequence | Meaning |
|--|--|--|
| 1 | Insignificant | The impact is so low that the organisation could tolerate it |
| 2 | Moderate | Some financial or operational impact on the organisation |
| 3 | Catastrophic | Significant damage, large financial losses, loss of life, extended system downtime or severe harm to reputation |

Once every risk has a consequence, calibrate. Look at all the risks side by side and let the team challenge each other, respectfully. A single solution being unavailable stops looking catastrophic when it sits next to a risk that could cost an employee their life.

### Rate the likelihood

Now consider everything you know, including the controls you already have. How likely is each risk?

| Score | Likelihood | Meaning |
|--|--|--|
| 1 | Unlikely | Your controls are highly effective, and the risk will likely not occur |
| 2 | Probable | Your controls need some improvement, or aren't fully effective |
| 3 | Likely | Your controls aren't effective at all, and the risk may be imminent |

Be brutally honest with these ratings. Again, widen the scale if you need to.

Some risks don't have controls that can lower the likelihood much. A rating of 3 doesn't mean your organisation is failing.

### Build the risk register and heat map

Start your risk register with the free [Risk Register](Risk-Register.xlsx) template, or create your own. Once it's filled in, you get a heat map showing how many risks fall into each category.

This is how consequence and likelihood combine into a rating:

||**Insignificant**|**Moderate**|**Catastrophic**|
|--|--|--|--|
|**Likely**|Medium|High|Critical|
|**Probable**|Low|High|High|
|**Unlikely**|Low|Low|Medium|

## Give every risk an owner

The risk owner is accountable for the risk and decides how to treat it. If you can't work out who that is, ask who would be called into the CEO's office if the risk happened. That's your name.

Don't make the Head of IT the owner of everything. They may not be the one running the controls, such as server backups, which they have probably delegated to a server administrator. People across the organisation have different responsibilities, so they will own different risks.

ISO 27001 also expects the risk owners to approve the risk treatment plan and accept the residual risk.

## Decide what to do about each risk

Some risks are so insignificant that you may decide to accept them. You won't add controls to reduce the likelihood, and you'll deal with the consequences if it happens.

Where you add a control to reduce the risk, you are choosing to mitigate it. You can also avoid a risk (stop doing the risky thing) or share it (through insurance or a supplier, for example).

## Treat the risks

You know where your risks are. What are you going to do about them?

In most cases you're already doing something. Almost every organisation runs some controls, even if nobody has labelled them "controls". In other cases you'll need to do something extra.

Stuck for ideas? Look at Annex A of ISO 27001:2022. It lists 93 controls in four groups: organisational, people, physical and technological.

Once you've picked your controls, implement them. Then update your [Statement of Applicability](statement-of-applicability.md) to match your risk treatment plan.

## Monitor your controls

Having a control is one thing. How do you know it works?

Take the backup example. Your backup software should be able to produce a report showing whether all your servers are being backed up. Download it, save it, and keep it as evidence that you checked. You can do the same for other checks.

Write down how often you will do each check. If you committed to once a month, do it once a month, keep the evidence, and act on any gaps you find.

## Third-party security controls

Take physical access to your office building, covered by controls such as A.7.1 (physical security perimeters) and A.7.2 (physical entry). What if you don't have a choice in how it's done? Some landlords include physical security in the lease, so as a tenant you inherit whatever the building provides.

You could argue that physical security is out of your scope, but you'd be wrong. Protecting the physical environment is a key part of defence in depth, and as the ISMS Owner you're obliged to make sure it works.

You are partly right, though. Operating the control is outsourced to the building owner, who runs it on your behalf. Your job is to check it works as expected.

Your lease may say who can access the building, when, and under what conditions, and as the tenant you have a say in who enters your part of it. That contract is the starting point for your control. From there, you can ask for access logs and follow up anything odd:

* Someone accessed the building at 1am. Is that normal?
* A terminated employee got into the building after leaving. Is that normal?
* The turnstiles failed and let anyone through. Is that normal?

Use scenarios like these to design controls on your side. Your team may not be the ones letting people through the door, but your team needs to review the logs and access lists. Your regular service review with the landlord is also the place to go through their reports and raise any problems.

## When a control fails

Sometimes the backup will fail. A control failure isn't good, but the ISMS expects you to act on it and improve.

Do a root cause investigation, fix what caused it, and record the improvement actions so you can show what you did. Keep monitoring the control. If your metrics don't improve, investigate again.

## Risks to get you started

Stuck for ideas on what could go wrong? Here are some to start with.

* Website defacement damaging your reputation
* A customer data breach caused by compromised credentials
* A system outage from hardware failure or cyber attack
* Legal exposure from weak data privacy practices (GDPR and the like)
* Shadow IT leading to data disclosure
* Users acting on phishing emails and giving up their credentials
* Ransomware disrupting the business and destroying data
* A supply chain compromise affecting a third-party service
* A misconfigured cloud service exposing sensitive data
* Bias or security vulnerabilities in AI and machine learning systems
* Gaps in remote work security and vulnerable endpoints
* Social engineering aimed at your staff

## Tips for a good workshop

* Have a senior leader open the workshop. Visible management support gets people engaged.
* Get everyone talking. The new manager who has just started may have seen things elsewhere that apply here.
* Some leaders bulldoze their way through meetings. They can have input, but don't let them dictate the outcome.
* Nominate a scribe to record the risks and outcomes. You'll need it as evidence for your ISO 27001 audit.
* Risk assessment never finishes. Revisit it at least every 12 months, or when your organisation changes significantly.

Without an effective risk assessment you can't have an effective ISMS, so give it the time it needs.
