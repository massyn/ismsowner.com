# Inventory of Assets

When you start your [risk assessment](risk-assessment.md), you'll find you have to keep an inventory of assets too. This page is for whoever has to build one.

## What is an asset?

An asset is **anything (or anyone) that has some inherent value** to the organisation. On its own that doesn't say much. "Value" is very subjective, so we need some guidance.

In ISO 27001:2022, the asset controls sit in the organisational group of Annex A. These are the ones to start with:

| Control | What it's about |
|--|--|
| A.5.9 Inventory of information and other associated assets | Keep an inventory of assets, including their owners |
| A.5.10 Acceptable use of information and other associated assets | Set rules for how assets are used and handled |
| A.5.12 Classification of information | Classify information by how much protection it needs |

## Asset categories

ISO 27005, the guidance on information security risk, gives examples of what an asset could be:

* Business processes and activities
* Information, such as proprietary recipes, designs and safety reports
* Hardware
* Software, whether on premises or SaaS
* Network
* Personnel
* Physical sites
* The organisation's structure

## Keep two lists

For your ISMS, I suggest two lists:

* The **primary** list is the high-level summary you need for the organisational risk assessment. It might have an asset called _eCommerce Websites_.
* The **secondary** list is the detail. It lists every website, and the primary list can link to it.

The same goes for servers. You won't assess risk for one server in your local computer room, you'll assess it for all servers. Take the risk of malware. Assessing it separately for every server and workstation would be hopelessly impractical. It makes far more sense to state _a risk of malware infection on all Windows servers can disrupt business operations_, list _Windows Servers_ as an asset, and keep every individual server on the secondary list.

## Classify your assets

Some assets matter more than others, so consider the [CIA](what-is-the-cia-in-the-isms.md) (confidentiality, integrity, availability) of each one:

* Payroll data may be highly confidential, but doesn't need to be available all the time.
* Your corporate website may not be confidential at all, but if customers can't reach it you could lose sales, so availability matters.
* Sales orders sent over EDI may not be very confidential, but integrity is crucial. Imagine an order for 10 new laptops changed to 10,000. Sending 9,990 extra machines would be a huge embarrassment, not to mention the lost revenue.

Score each asset on all three, here from 1 (low) to 3 (high). The highest score is the result for that asset.

|**Asset**|**Confidentiality**|**Integrity**|**Availability**|**Result**|
|--|--|--|--|--|
|Payroll data|3|2|1|3|
|Corporate website|1|2|2|2|
|EDI Sales Order|1|3|2|3|

## Example inventory

Record the result in your inventory. Add more fields if you need them, and treat the inventory as a controlled document by following your [document management](document-management.md) process.

|**Category**|**Identifier**|**Owner**|**Classification**|**Date Reviewed**|
|--|--|--|--|--|
|Hardware|Windows Servers (link to server list)|B.Gates|3|2026-01-30|
|Software|eCommerce websites|J.Bezos|2|2026-09-20|
|Hardware|Electric Vehicles|E.Musk|2|2026-02-20|
