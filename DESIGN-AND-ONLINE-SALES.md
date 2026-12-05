# From memorial design to online sales

We want to use Grok Bots to help run the craft business as well as the office: design monuments, prepare material orders, build the website, make promotional materials and sell online. The goal is for those jobs to share the same product and order information, so nothing has to be copied by hand from the website to the workshop.

## What the bots would make

These roles are part of the [planned 16-bot team](WORKING-WITH-BOTS.md). The Product Catalogue bot maintains the approved product data, and Inscription and Proofing tracks the exact lettering and its approval separately from the design preview.

| Role | Output | What a person approves |
| --- | --- | --- |
| **Memorial Design and 3D** | Design options, engraving layouts, customer-facing 2D/3D previews and a draft technical drawing | The workshop checks dimensions, material, site constraints and buildability. The customer approves the exact inscription and layout. A visual preview is never a production drawing. |
| **Sourcing and Purchasing** | A materials list from the approved drawing, a comparison of actual supplier offers, and a draft purchase order covering finish, quantities and lead time | The owner checks stock, samples, substitutions and prices, then approves or places the order. The bot doesn't assume availability. |
| **Website and Online Store** | A catalogue, product pages, an enquiry form, a configurator for supported options and, later, a checkout or deposit step | The owner approves what goes live, price rules and service areas. The shop must not promise a final price or installation date it cannot confirm. |
| **Marketing and Creative** | Brochures, social posts, product photos or labelled concept renders, short videos and draft ads | The owner approves publication and spending. Use original or licensed assets. Don't use a family's name, inscription or photos without permission. |

## How one order would move

1. A family finds a design on the website, picks a material and finish from the catalogue, and sends an enquiry. They can still talk to a person instead of using the form.
2. The intake bot creates an order record. It flags anything missing, such as dimensions or installation access. The design bot prepares a preview. The quote bot prices only confirmed options and marks the rest as open.
3. For a standard product with verified options and pricing, the goal is to support online ordering. For custom memorials, use a reviewed quote first. Where appropriate, add an online deposit after the customer accepts the quote. Payment alone never releases work to the workshop.
4. After the customer approves the current design and inscription, and the workshop confirms site measurements, the purchasing bot prepares the material order. Once a person approves it, the work order and installation checklist use that same revision.
5. If the design changes after approval, flag the quote, draft purchase order and work order for review. Don't silently buy different material or engrave an old inscription.

A small product catalogue would be the shared source for the shop and promotional material: design ID and revision, allowed materials and finishes, options, price basis and approved images. The individual order record would hold the customer's choices and approvals separately. A configured order should carry its product ID and revision into the work order.

## What we would build first

- **First trial:** keep the [fictional order](ROADMAP.md) and add a single mock product page, a design preview and a draft material order. Test that a changed inscription stops the order at the right point. No live orders or payments.
- **First public site:** publish a small catalogue, explain what can be customised and open an enquiry form. Start with a brochure and a handful of reusable product and social assets.
- **Online sales:** add tested options and checkout only when pricing, availability, delivery or installation and after-sales handling are ready. Keep a reviewed path for one-off work.

These are plans, not a live shop or results from a completed trial.

[Project overview](README.md) · [Working principles and bot roles](WORKING-WITH-BOTS.md)
