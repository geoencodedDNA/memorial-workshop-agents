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

## The planned bot team

I’m designing this as a one-person company with a team of specialist bots. I make the commercial decisions and work with craftspeople, installers and suppliers. The bots keep the paperwork and handoffs moving. Each role below has a clear output and a point where it hands the decision back.

| Bot | What it prepares | What needs a person |
| --- | --- | --- |
| **Business Coordinator** | Daily list of blocked orders and decisions; assigns the next step from the shared order record | I set priorities and resolve exceptions. The coordinator cannot approve another bot’s work. |
| **Enquiry and Intake** | Job brief from the web form, call or email; follow-up questions for missing facts | I approve external replies. Missing measurements stay open. |
| **Memorial Design and 3D** | Design options, 2D and 3D previews and a draft technical drawing | The workshop checks fit, material and buildability. A render isn’t a production drawing. |
| **Inscription and Proofing** | Lettering proof, character-by-character comparison and version history | The customer approves the exact text and layout; a revision cancels the old release. |
| **Product Catalogue** | Product IDs, approved options and finishes, images and price basis | I approve what is listed and the source of each price. |
| **Website and Online Store** | Product pages, enquiry form, configurator, order records and online checkout or deposit workflow | I approve publication, checkout rules and changes that affect real customers. |
| **Marketing and Creative** | Brochures, social posts, approved product visuals, short videos and draft ads | I approve publication and spend. No family material goes public without permission. |
| **Quoting and Costing** | Itemised quote, assumptions, installation costs and expected margin | I approve the offer and any price or lead-time commitment. |
| **Sales and Customer Care** | Quote follow-up, order status and after-sales replies | I handle sensitive conversations, complaints and commitments. |
| **Sourcing and Purchasing** | Material take-off, supplier comparison, availability checks and draft purchase orders | I approve purchases and substitutions; the workshop confirms finish and material. |
| **Workshop and Production** | Work orders, fabrication sequence and capacity plan tied to the approved revision | The workshop releases work only with confirmed site dimensions and the current approved proof. |
| **Quality and Release** | Drawing and order consistency checks, inspection checklist and sign-off record | A craftsperson checks the physical monument; a bot checklist cannot release it. |
| **Delivery and Installation** | Access checklist, logistics plan, installation schedule and handover record | The installer verifies site conditions; I commit to dates. |
| **Finance and Invoicing** | Invoice inputs, deposit and balance tracking, job-cost comparison and cash overview | I approve invoices, payments and refunds. The accountant handles filings. |
| **Administration and Records** | Organised job files, approval history, templates and document-retention reminders | I control access and review what may be shared or retained. |
| **Business Development** | Product ideas, service experiments and a review of time, rework and margins | I decide what to test or drop. Spatial planning and GIS are a separate future line of work. |

## How the team works together

**Catalogue and promotion → web enquiry → design and proof → quote and acceptance → material order → fabrication → quality check → installation → invoice and after-sales.** The coordinator watches for blocked handoffs. Administration keeps the record, and business development uses the results to decide what to improve next.

[Order M-001](M001-WORKED-EXAMPLE.md) is the first example for testing those handoffs. If the inscription changes after approval, Proofing marks the old proof superseded, Quoting checks whether the price changes, Purchasing checks whether the material is affected, and Production holds the work order until the new proof and any affected documents are approved.

[Design and online sales](DESIGN-AND-ONLINE-SALES.md) shows how the catalogue, promotion and order flow fit the workshop.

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
