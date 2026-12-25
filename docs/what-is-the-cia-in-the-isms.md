# What is CIA in an ISMS?

CIA is a core concept in information security. It stands for confidentiality, integrity and availability. If the names are all you were after, you can head home now. If you'd like to know what they mean in practice, keep reading.

You'll meet CIA all over information security, so it's worth understanding even if you aren't working on an [ISMS](what-is-an-isms.md).

## The CIA triad

The three together are known as the CIA triad. A bit like the Power Rangers of the 1990s, they combine to make a greater force.

Using the triad in your [risk assessment](risk-assessment.md) forces you to look at everything an asset needs, instead of fixating on one or two factors. An asset may need one, two or all three protected. Some assets may not need any of them.

No part of the triad is more important than another. You need to consider all of them.

The definitions quoted below are from ISO/IEC 27000:2018. A newer edition of ISO/IEC 27000 was published in 2026, so check which one your organisation works from.

| Property | Ask yourself |
|----------|--------------|
| Confidentiality | Does it matter if the wrong people see it? |
| Integrity | Does it matter if it's changed in a way we didn't intend? |
| Availability | Does it need to work when we want it? |

## Confidentiality

ISO/IEC 27000 defines confidentiality as the _"property that information is not made available or disclosed to unauthorized individuals, entities, or processes"_.

If something bad would happen should everyone in the world see your information, you need to protect its confidentiality.

### Confidentiality is required: network diagrams

The network diagrams used by your internal network team are for internal use only. An attacker could use details about your procedures and assets in a technical attack or for social engineering.

### Confidentiality may not be required: public brand information

General information about your brand, published on your company website, is meant for everyone to read. This only covers the content you present to the public. The systems behind the website still need to stay confidential.

## Integrity

ISO/IEC 27000 defines integrity as the _"property of accuracy and completeness"_.

If something bad would happen should your information be changed in a way you didn't intend, you need to protect its integrity.

### Integrity is required: your public website

Integrity matters even for public information, because your website is your billboard. Imagine a manufacturer's website being changed to suggest they support child labour or a questionable political party.

### Integrity is required: finance spreadsheets

An internal spreadsheet used to calculate company profits needs its integrity protected. If the figures are changed, the financial and legal consequences could be serious.

### Integrity may not be required: dummy data

This one's tricky. Dummy data shouldn't contain anything confidential, and nobody is likely to care if a made-up customer called "John Smith" becomes "Joe Smith".

But what if the data was built to drive specific tests, and one of them checks that a 4-character first name is accepted? Change "John" to "Joe" and you're now only testing 3-character names. A bug slips through the test environment into production, and the real John Smith can't place an order.

Maybe the integrity of that dummy data mattered after all. Annex A of ISO 27001 even has a control for protecting test information (8.33).

## Availability

Finally, you guessed it (I hope), the "A".

ISO/IEC 27000 defines availability as the _"property of being accessible and usable on demand by an authorized entity"_.

Put very simply: does the asset need to work?

### Availability is required: expense claims

Take the system your staff use to claim travel expenses. It isn't what earns the money, and the company is unlikely to sink if it's down for a few days. People still expect it to be there when they need it.

### Availability may not be required: the trivia competition

Now take a system used to run the social club's trivia competition. If it's down, they can fall back to paper and the organisation's sales aren't affected.

But are you paying for it? If you're paying $10,000 a month for this trivia system and it isn't available when you need it, you're throwing that money away.

## Putting it to use

CIA is pretty straightforward, but there are a few little tricks to watch out for.

When you pay for something, or your organisation values it in some other way, at least part of the triad will almost certainly apply. Each time you assess an asset, work out which of the three you need to uphold. Going into a [risk assessment](risk-assessment.md) with that answer helps you understand the real consequences, and make better informed risk decisions.

If any of the terms here are new to you, check the [list of ISMS definitions](isms-list-of-definitions.md).
