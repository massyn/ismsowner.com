# ISMS Document Management

You're running an [Information Security Management System](what-is-an-isms.md) (ISMS) to improve your organisation's security. You can't do that without accurate, consistent records of the issues raised and the decisions taken. ISO 27001:2022 covers this in clause **7.5**, Documented information (see [ISMS ISO Standards: summarised list](isms-iso-standards-summarised-list.md)).

## What counts as a document?

If your first thought is _Microsoft Word documents_, you're only partly right. In an ISMS, a "document" is **any piece of information** that drives the ISMS or shows that it's working. For example:

* ISMS Policy (or ISMS Charter)
* ISMS Scope
* [Asset Inventory](inventory-of-assets.md)
* [Risk Assessment](risk-assessment.md)
* Remediation plans
* Skills and training plan
* Management review meeting minutes
* Communication plan
* Controls and control procedures
* Evidence of control execution
* Monitoring dashboards

## Make it available

Your ISMS team must know where the information is and have the access they need to reach it. The technology doesn't matter. A shared drive, Microsoft SharePoint or Google Docs will all do, as long as the team can get to the documents when they need them.

Watch out for uncontrolled copies, such as a printout. Changes to the original never reach the printed page. State in your ISMS that the repository is the single source of truth, and that the team must always go there for the current version.

## Identify your documents

A folder full of files doesn't give anyone confidence that your documents are under control. Use a naming convention that tells you at a glance which are key ISMS documents, which relate to risks, which relate to controls, and so on. I don't mind what the convention is, as long as you can find a document quickly.

Give every document a title and description, and record the author, a reference number, or both.

## Protect the repository

Decide up front:

* Who needs read access?
* Who can make changes?
* How is access split up? Some people may update some sections and not others.

These decisions protect the integrity of your ISMS. When you review a document, you need to be confident nobody has tampered with it and that it records what was actually decided. The more people who can write to the repository, the harder that is to claim.

The repository is an information asset like any other, so include it in your ISMS and limit access to the people who need it.

Check your backups too. Don't assume they happen automatically. Is the repository protected from accidental or malicious destruction? Treat ISMS documents as you would any other important business record, and consider [confidentiality, integrity and availability](what-is-the-cia-in-the-isms.md).

## Control versions

What changed? Who changed it? Why? Who approved it? You may be asked these in an audit, or when something goes wrong.

Some documents need review and approval when they're created or changed. Define which ones in your ISMS policy. Two examples:

* **Your organisation buys another business.** Bringing it into your ISMS means updating the ISMS Policy and ISMS Scope. A management review meeting approves the change and minutes it, and a senior member of the ISMS (possibly the head of department) signs off the documents, because the policy dictates how risk assessments and controls are run from then on.
* **A control turns out to be ineffective.** The control owner finds a mistake in the procedure and raises a remediation task to fix it. That change may not need formal approval, but the new and previous versions must both be available. Later, the history helps explain why old results and evidence differ from what you'd expect today.

## Decide how long to keep things

It's like asking how long a piece of string is. Some laws require financial records to be kept for years (often seven), while privacy laws can require you to keep personal information no longer than you need it. Your control evidence may contain sensitive data, so know what you're storing and follow the rules in your jurisdiction.

For the ISMS documents themselves, ISO 27001 doesn't set a period. My advice is to keep them for as long as it makes sense, in line with your version history.

## Review regularly

No document stays right forever. A regular review cycle does a lot to improve your document management.

Set a frequency for each type of document. You might review the ISMS Policy and Scope every six months, and control procedures every quarter. Whatever you choose, track what's due and follow through on the updates.

## Formats

Your ISMS can hold almost anything, including:

* Microsoft Office documents
* Log files
* Photos and screenshots
* PDFs
* Text files
* CSV or JSON data dumps
* Video, such as a physical site inspection, if it makes sense

## Choose your tools

Your organisation probably has a document management system already, so you shouldn't need to buy anything. Prefer a wiki to Office documents? Why not. Use what you like, as long as you can show the data is protected and version controlled.

The most basic option is a shared folder on a file server. It's easy to reach but has no real version control. Some organisations make a new file for every version (**My File - version 1.1.docx**). That's a very poor way to work, and leaves copies of different versions floating around. Tools such as Microsoft SharePoint keep version history, support approval workflows and let you lock folders against unauthorised changes.

ISO 27001 gives you plenty of room here. Meet its requirements, then pick the system that works for your organisation.
