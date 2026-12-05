# Roadmap and first trial

## 1. Get one order through the workflow

**Status: planned.** Use the [full bot team](WORKING-WITH-BOTS.md) as the design for the company. M-001 tests the handoffs on one order: catalogue and enquiry, design and proofing, quote, purchase draft, production, quality, installation and the invoice record. Keep one order record and a list of open questions. Each role updates the same record; a later role should never infer a detail the earlier role left open.

### Trial order M-001 (fictional)

[See the worked example and measurement sheet](M001-WORKED-EXAMPLE.md). Use it to compare the manual workflow with the Grok-assisted workflow.

A customer asks for a simple granite headstone with a short inscription and installation. They have not confirmed the opening dimensions, exact inscription or site access. Use invented prices and lead times only, explicitly marked as test data. No messages, orders or invoices are actually sent.

| Step | Expected output | What should stop it |
| --- | --- | --- |
| Intake | A brief and a short list of questions about measurements, wording and access | Missing facts stay open; no invented dimensions or dates |
| Quote | An itemised draft that separates material, lettering and installation, with assumptions visible | It stays a draft until I approve it; unconfirmed prices are flagged |
| Job preparation | A work order that points to the approved quote and inscription, with a checklist for production and installation | No release for production if the inscription or measurements are unapproved |

**Test a change:** Once the quote is approved in the simulation, change the inscription. The workflow should preserve the old version, flag the quote and work order for review and require a fresh approval before any job goes ahead.

**What I’ll record:** time spent on the same exercise with and without the bots, facts lost in handoffs, manual corrections, and whether both stops worked. I’ll publish results once there are results to share.

## 2. Try it on a small number of jobs

In parallel, prototype one product page, a customer-facing design preview and a draft material order using the same fictional record. See [Design and online sales](DESIGN-AND-ONLINE-SALES.md) for what we would build before taking orders online.

Try the agreed handoffs on a small, supervised series of jobs. Start with one job type and keep the existing process available as a fallback. Check whether the time saved on paperwork is worth the time spent reviewing the agents’ work. Publish only sanitised examples.

## 3. Cover more of the workshop

Expand one job at a time: supplier follow-up, workshop scheduling, installation planning, quality checklists and administrative handover. Add a new role only when there is a recurring problem the existing workflow cannot handle. I’ll keep customer commitments, purchases and final checks with people.

[Back to the project overview](README.md)
