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

## Coverage for a one-person company

The three pilot bots are enough to test a handoff, but they do not cover the whole company. The map below is the intended coverage. A role can be a checklist or a saved routine inside a bot; it does not have to be a separate bot. Configure more only when a supervised trial shows a recurring bottleneck.

| Work area | What I want help with | Who makes the call |
| --- | --- | --- |
| **Sales and customer care** | Enquiries, draft quotes, follow-ups, order status and after-sales requests | I approve prices, dates, replies and complaint resolutions. |
| **Memorial design** | Drawing options, 2D/3D previews, inscription layouts and revision tracking | The customer approves the proof; the workshop checks the buildable drawing. |
| **Materials and workshop operations** | Compare supplier offers, draft purchase orders, prepare work orders, schedule fabrication and installation, and assemble quality checklists | I approve purchases and commitments. The craftspeople verify the site, inspect the work and sign off the installation. |
| **Website, catalogue and promotion** | Product pages, catalogue upkeep, supported configurations, brochures, social content and draft ads | I approve publications, price rules and campaign spend. |
| **Administration and finance** | Prepare invoice inputs and documents for the accountant, flag overdue payments and show costs against quotes | I verify the records and approve invoices, payments and refunds. The accountant handles filings. |
| **Owner’s overview and improvement** | A short daily list of blocked orders and decisions; a weekly view of time, rework and margin | I set priorities and decide what to change, automate next or stop. |

The pilot is **Intake → Quoting → Workshop and Installation**, with me coordinating and supplying approved designs and supplier inputs. Next add repeatable design and purchasing tasks, then the storefront and promotional work. After-sales and invoice preparation can begin as checklists before becoming agent workflows. A coordinator becomes useful when I’m spending time reconciling several jobs, not on day one. Spatial planning and GIS remain a separate future line of work.

See [Design and online sales](DESIGN-AND-ONLINE-SALES.md) for what the catalogue, promotion and order flow have in common.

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
