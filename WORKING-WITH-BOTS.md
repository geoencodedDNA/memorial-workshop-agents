# How we plan to work with Grok Bots

I’m taking over a family stonework business. We’ll start with headstones and inscriptions and try to give each job one clear path from the initial enquiry to installation. The public experiment is to see which parts of running a small workshop are worth handing to bots and which still need a person.

## The rules we want to test

1. **Start with one job type.** A repeatable workflow for memorial orders comes before extra tools, new services or a bigger bot team.
2. **Keep one record per order.** Use an order ID and a revision. Keep the approved brief, quote and inscription together; each bot works from the same version. A chat message alone is not an approval.
3. **Show what’s missing.** A bot may draft a question, but it does not invent measurements, spellings, supplier prices, availability or deadlines. Mark an assumption as an assumption and give it an owner.
4. **Let people make commitments.** I approve customer messages, prices, purchases and dates. The customer confirms the inscription and layout. The workshop team verifies site measurements and checks the physical work before release.
5. **Reopen the right approvals when something changes.** If the inscription changes after approval, keep the old version, update the draft, flag affected documents and stop production until the new version is approved.
6. **Keep the experiment shareable.** Use fictional orders first. Publish blank templates, fictional examples and what we learned, not names, inscriptions, grave locations, family photos, supplier terms or customer messages.
7. **Measure the boring things.** Compare time spent, manual corrections and missing details against the same job done by hand. Keep the old process available if the new one makes work harder.

## Three roles for the first pilot

| Planned bot | What it takes in | What it hands back | When it stops |
| --- | --- | --- | --- |
| **Enquiry and Intake** | A sample enquiry and our intake checklist | A job brief and a short list of follow-up questions | No customer message is sent. Missing details stay open. |
| **Quoting** | The confirmed brief and dated prices from approved sources | An itemised draft quote and a list of assumptions | No price or delivery date is promised. I approve the quote before it goes out. |
| **Workshop and Installation** | The approved quote and current inscription proof | A work-order draft, materials list and installation checklist | No production release without approval of the current proof and confirmation of site measurements. |

I’ll coordinate the first runs myself. If the handoffs become repetitive, a coordinator bot can prepare a list of blocked orders and decisions for me. It won’t approve its own work or override the person responsible.

## Roles we can add later

The [design, promotion and online sales plan](DESIGN-AND-ONLINE-SALES.md) covers the roles that prepare memorial designs, keep the website catalogue current and make campaign materials. The first prototype uses the same fictional order as the workshop trial.

- **Suppliers and Purchasing:** compare written offers, track lead times and flag missing confirmations. A person places orders.
- **Scheduling and Follow-up:** suggest a workshop and installation schedule based on confirmed materials and capacity. A person commits to dates.
- **Quality and Handover:** check document versions and prepare the final checklist. The person doing the work checks the actual monument.
- **Office Administration:** assemble job documents and draft reminders. Keep invoices and accounting in the existing system; don’t have a bot send invoices or move money.
- **Business Development:** keep a backlog of ideas and compare them against what the workshop actually needs. Spatial planning and GIS may become a separate line of work later and won’t go into the memorial pilot.

These are planned roles, not a list of active bots. Some may work better as a checklist or a saved procedure than as separate agents.

## A handoff anyone can copy

~~~text
Order ID / revision:
Stage and next owner:
Confirmed facts (with source or date):
Open questions and who can answer them:
Latest draft or approved document:
Approval needed before the next step:
~~~

[The first fictional order](ROADMAP.md) · [Back to the project overview](README.md)
