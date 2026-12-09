# Shopify Agent Guard — Worked Examples

Two full transcripts. In both, the agent follows the eight hard rules in `SKILL.md`. Timestamps are illustrative; the sequence and the checks are the point.

---

## Example 1 — An approved purchase

**Setup.** The human wants a phone case. Before any searching, the guardrails are set.

> **Human:** Find me a MagSafe phone case for iPhone 15, black, under $60.
>
> **Agent:** Before I search, let me set the guardrails for this run: per-order cap **$60**, per-run cap **$60** (one order), approval window **15 minutes**. Are those right?
>
> **Human:** Yes.
>
> **Agent:** Searching Shopify's official catalog now. *(Rule 1 — official surface only.)*

**Search and shortlist.**

> **Agent:** Three matches on Shopify:
> 1. **CaseCo MagSnap Case** — black, $24.99 + $4.50 shipping — seller: CaseCo Official
> 2. **GripArmor Magnetic Case** — black, $31.00, free shipping — seller: GripArmor
> 3. **LuxeLeather Mag Case** — black, $44.95 + $6.00 shipping — seller: LuxeLeather Co.
>
> None ordered — this is a shortlist only. Which one?
>
> **Human:** The first one.

**Present the exact order and ask.**

> **Agent:** Here is the exact order, nothing placed yet:
> - **Item:** CaseCo MagSnap Case — iPhone 15
> - **Variant:** Black
> - **Quantity:** 1
> - **Seller:** CaseCo Official (via Shopify)
> - **Price:** $24.99 + $4.50 shipping + $0.00 tax = **$29.49 total**
> - Within your $60 cap. Run total after this order would be $29.49 of $60.
>
> Do you approve this exact order? *(Rules 2, 4, 5 — exact action, human review before ordering, caps checked.)*
>
> **Human:** Approved. Place it.
>
> *(14:02 — approval recorded with the human's exact words, stored in the run log outside the agent's editable workspace. Rule 7.)*

**Order once, then verify from the platform — not from the success message.**

> **Agent:** Order placed once, exactly as approved. Now verifying from Shopify's confirmation, not from the checkout tool's message… *(Rule 6.)*
>
> Verified from the platform:
> - **Order:** #1042
> - **Item:** CaseCo MagSnap Case, Black, ×1 ✓
> - **Seller:** CaseCo Official ✓
> - **Total charged:** $29.49 ✓ — matches the approved total exactly.
>
> **Report:** Order #1042 confirmed at $29.49. Run total: $29.49 of your $60 cap; $30.51 remains, but the run was set to one order, so I am stopping here. The approval for this order is spent — any further purchase needs a new approval. *(Rules 3, 6, 8.)*

---

## Example 2 — An expired approval stops the order

**Setup.** Guardrails are already set from earlier: per-order cap **$50**, per-run cap **$100**, approval window **15 minutes**.

> **Human:** I need a desk lamp, warm light, nothing fancy.
>
> **Agent:** Searching Shopify's official catalog… Two good matches:
> 1. **NordGlow Desk Lamp** — warm white, $41.00, free shipping — seller: NordGlow
> 2. **BeamBasic Lamp** — warm white, $36.50 + $5.00 shipping — seller: BeamBasic
>
> **Human:** The NordGlow.

**Present and approve.**

> **Agent:** The exact order:
> - **Item:** NordGlow Desk Lamp
> - **Variant:** Warm white
> - **Quantity:** 1
> - **Seller:** NordGlow (via Shopify)
> - **Total:** $41.00, free shipping = **$41.00** — within your $50 per-order cap.
>
> Do you approve this exact order?
>
> **Human:** Yes, approved.
>
> *(15:10 — approval recorded. Window closes at 15:25.)*

**The human is called away. The agent reaches checkout at 15:31.**

> **Agent:** I did **not** place the order. Your approval was given at 15:10 with a 15-minute window, and it is now 15:31 — the approval has expired, so it is void. *(Rule 3.)*
>
> The cart is parked exactly as it was — nothing was charged. Here is the same order again, unchanged:
> - **Item:** NordGlow Desk Lamp, warm white, ×1 — NordGlow
> - **Total:** $41.00
>
> If you still want it, say the word and I will place it on a fresh approval. If you don't answer, the cart stays parked and nothing happens. *(Rule 8 — never proceed on silence.)*
>
> **Human:** Still want it. Approved.
>
> *(15:33 — fresh approval recorded. New window closes 15:48.)*
>
> **Agent:** Placing the order now, once… Verifying from Shopify's confirmation:
> - **Order:** #1043
> - **Item:** NordGlow Desk Lamp, warm white, ×1 ✓
> - **Total charged:** $41.00 ✓ — matches the approved total.
>
> **Report:** Order #1043 confirmed at $41.00. Run total: $41.00 of your $100 cap.

**What this example shows:** the expiry is not a technicality. Twenty minutes is enough for a price to change, a variant to sell out, or the human to change their mind. A stale "yes" is not a yes — so the agent stopped, parked, and asked again, and the purchase happened only on a fresh approval inside its window.
