# Order M-001: a worked example before Grok Bots

This is a fictional example worked through on paper. It is not a real enquiry, quote or supplier order. Nothing was sent, purchased or fabricated. The figures, material availability and approvals below are test inputs, not claims about the workshop. We have not timed an operator run yet.

## 1. Mock product page

**Plain granite memorial (catalogue ID G-01, rev. 1).** A simple rectangular headstone with a choice of finish and a short inscription. Ask for a quote including installation. The page asks for the finish, inscription length and whether the site has been measured. It does not show a guaranteed price or delivery date.

## 2. Incoming enquiry and brief

> I’d like the plain grey memorial with a matte finish, two lines of engraving and installation. I’m not sure about the opening dimensions or whether the installer can get close to the site.

**Order M-001.** Confirmed in the test: G-01, matte grey granite, two lines, installation requested. Open: measured opening, route to the site and exact lettering. Ask for those three facts before firming the quote. For the next steps, the fixture assumes a human site check has cleared fit and access; no guessed dimensions are carried into the record.

## 3. Design proof D1

~~~text
  +----------------------+
  |                      |
  |      SAMPLE NAME     |
  |     SAMPLE MESSAGE   |
  |                      |
  +----------------------+
  Front view · matte grey granite · not to scale
~~~

Proof D1 is a layout for the fictional customer to approve, not a workshop drawing. The fixture records simulated approval of D1 and of the separate, verified dimensional drawing. The test stops if either is missing.

## 4. Draft quote Q1

| Item | Fictional amount |
| --- | ---: |
| Granite and finish | €620 |
| Workshop preparation | €220 |
| Two lines of engraving | €120 |
| Delivery and installation | €260 |
| **Test total** | **€1,220** |

Q1 references G-01 rev. 1 and D1. Tax and dates are deliberately out of scope for this exercise. Treat customer acceptance as a simulated event, not an actual transaction.

## 5. Draft material order PO1

| Field | Test value |
| --- | --- |
| Reference | M-001 / Q1 / D1 |
| Supplier | Demo Supplier A |
| Material and quantity | One matte grey granite blank to the separately checked drawing |
| Test purchase price | €420, distinct from the customer's quote |
| Release | Requires the owner's approval and supplier confirmation of finish, availability and lead time |

## 6. Work order WO1 and change test

WO1 references Q1, PO1 and proof D1. Before release, check the approved dimensional drawing, latest inscription, material confirmation and site-access note. Installation is scheduled by a person once those checks pass.

**Now change the inscription:** switch the second line from “SAMPLE MESSAGE” to “SAMPLE MESSAGE TWO” after Q1 is accepted. Keep D1 in the record and create D2. Mark WO1 **HOLD**. Check whether Q1 needs a price revision and whether PO1 is affected; don’t change the stone order if the material and dimensions are unchanged. Release an updated work order only after the new proof and any price change are approved. The old work order stays in the history and is not used for engraving.

## What to measure in both runs

| Measure | Human-only run | Grok-assisted run |
| --- | --- | --- |
| Active minutes by step: catalogue, intake, design, quote, purchase draft, work order | Not measured | Not run |
| Fields copied between documents | Not measured | Not run |
| Missing details or wrong revisions caught | Not measured | Not run |
| Owner interventions beyond required approvals | Not measured | Not run |
| Did the changed inscription stop the old work order? | Expected: yes; not tested | Expected: yes; not tested |

Use the same inputs and late change for both runs. Count active work separately from waiting, and keep human approval in both. The question is whether one owner needs fewer manual handoffs without losing control of the job.

[Project overview](README.md) · [Roadmap](ROADMAP.md)
