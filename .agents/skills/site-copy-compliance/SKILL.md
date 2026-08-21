---
name: site-copy-compliance
description: Use when editing, adding, or reviewing ANY user-visible copy on littlesoftware.info — product descriptions, section headings, the company section, meta description, or a new product entry. This site doubles as a verification document read by bank compliance analysts (Wise Business) and by corporate clients' compliance teams, so wording is constrained by what the company has formally declared. Covers the source of truth for those declarations, the test to run before publishing, the wording that must not change, what must never be published, and when to stop and ask Arian.
---

# Site Copy Compliance

`littlesoftware.info` is not just marketing. It is a **verification document**.

Little Software LLC gave the site's address to Wise Business during account
onboarding, and gives it to corporate clients during compliance checks. An
analyst opens the site and checks that **what they see matches what was
declared**. The activity itself is not what causes problems — a mismatch between
the two descriptions is, because a mismatch is what opens a manual review.

## Source Of Truth (Read Before Editing Copy)

The governing brief lives in a **different repo**:

```
/Users/arian/Documents/LittleSoftwareLLC/Sociedad/BRIEF_SITIO_WEB.md
```

It contains the literal text declared to Wise. Read it before changing copy —
this skill summarizes the standing rules but the brief is authoritative, and it
gets updated as the company's situation changes.

## The Test

Before publishing anything new, ask: **does this contradict what was declared to
Wise or to the client?** Specifically, does it suggest any of:

- selling to consumers
- payment processing
- holding third-party funds
- gambling activity
- ownership of something belonging to a third party

If yes to any, **ask Arian before publishing**.

## Scope Includes Linked Sites

The analyst clicks through. `misterf.us` and `minimo.matandile.games` are part
of what gets read, even though they live in other repos. When a change here
describes a linked product, check that the linked site actually says the same
thing — the two must not disagree.

## Standing Rules

**Revenue framing.** The "Our own products" section must open by stating that
revenue comes from professional software engineering and consulting services for
business clients, and that the products are in-house work. The products are not
hidden, but the site must make clear where the money comes from. Do not retitle
the section to anything that reads like a sales catalog.

**No consumer-audience language for the products.** Do not describe products as
being for families, classrooms, students, self-directed learners, or any other
end-user audience. Describe them as in-house work instead. The declaration says
the company operates B2B only and has no consumer customers.

**No direct-sale surface.** No prices, cart, subscription plans, checkout, or
"buy now" anywhere on the site.

**Do not change these** — they are correct and load-bearing:

- Legal form: *Limited Liability Company* (the D&B profile has it wrong; this
  site is the good reference).
- Location: "Naples, Florida" — city and state only. Never add the street or
  apartment number; the registered address is the family home.
- Contact: `hello@littlesoftware.info`.
- The Phaser Editor 2D paragraph, which credits the founder while acknowledging
  it *"has continued to lead since it became part of Phaser Studio"*. This is
  the model for describing anything a third party owns.

## Never Publish

- **Anything about the new client** — not Playson, not RedPlay, not the sector,
  no logos, no case studies, no references — **until the contract is signed by
  both parties**. Announcing a relationship that does not yet exist, to a bank
  verifying the declared source of income, is the worst version of this mistake.
- **Invented or "representative" clients or case studies.** A client list that
  does not hold up is worse than having none.

## Current Product Framing

**Mister F** — described as **"In open pilot"**. Use that exact framing: it is
the same word `misterf.us` uses about itself, so the two pages agree. Do **not**
call it "early stage development" — that is false (the product is live, with
real pilot teachers and a published price) and creates a new contradiction in
the same direction as the one this framing exists to close.

Mister F publishes a consumer price (credits in USD 5 packages) on its own site.
The mitigation, decided by Arian on 2026-08-20: **Mister F will never bill
through Wise.** The Wise account is for the EUR B2B income from the European
corporate client, so the declared expected incoming volume stays accurate. As of
that date Arian could not amend the Wise declaration and chose not to; if that
changes, the residual *"operates B2B only"* wording is what should be corrected
there rather than by distorting the site.

**Minimo Games** — listed under our own products with no qualifier. Its
ownership was in discussion with Phaser Studio; per Arian, Phaser has no
interest in it, and written confirmation is still pending. **Leave it as is.**
If it ever needs qualifying, the Phaser Editor paragraph is the model. It has no
payment surface implemented (verified 2026-08-20).

**Matandile Games** — in-house studio and publishing label. Described as
internal project work, with no end-user audience named.

## Stop And Ask Arian When

- A product starts charging an end user. Then **the declaration is what needs
  fixing, not the site** — do not paper over it with site copy.
- A new product, client, or revenue line would appear on the site.
- Any edit would touch the items under "Do not change these".
