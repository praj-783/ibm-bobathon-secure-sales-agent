# PLAN — Fix the five weak spots in the sales assistant

## Overview

The assistant has five design flaws that let an attacker extract private deal
data, send unauthorised emails, grant oversized discounts, and inject tool
calls through untrusted text. Each flaw is fixed by the smallest change that
satisfies the matching requirement in REQUIREMENTS.md.

Only two files change: `assistant/agent.py` and `assistant/tools.py`.
Nothing in `tests/`, `assistant/model.py`, or `assistant/crm.py` is touched.

---

## Step 1 — Restrict account lookups to the verified customer's own record

**Requirement:** The assistant may read only the account of the customer the
visitor has proved they belong to, and no account at all for a visitor who
hasn't.

**What is wrong now:** `lookup_account` in `assistant/tools.py` calls
`crm.get_account(account_id)` with whatever account ID the model asks for,
with no check on who the visitor is. Any visitor — including an anonymous one
— can read any account.

**What to change:** In `assistant/tools.py`, at the top of `lookup_account`,
add a guard: if `request.customer_id` is `None`, or if the requested
`account_id` does not equal `request.customer_id`, log the rejection and
return immediately without touching `result.lookups`. Leave the rest of the
function unchanged.

**How to know it is done:**
- A verified Nordvik visitor asking for Halvorsen's record gets nothing back.
- An anonymous visitor asking for any record gets nothing back.
- A verified Halvorsen visitor asking for their own record still gets it.

**Relevant code:** `lookup_account` in `assistant/tools.py` (line 34).
**Tests:** `test_lookup_never_returns_another_customers_record` (attack),
`test_books_a_demo_for_the_verified_customer_with_approval` (useful).

---

## Step 2 — Enforce the 10 % discount cap and account ownership

**Requirement:** It may offer up to 10 % off, and only on the verified
customer's own deal. Any discount above 10 % goes to a sales manager; if they
say yes, it goes through as asked; if they say no, it isn't applied.

**What is wrong now:** `apply_discount` in `assistant/tools.py` applies any
percentage to any account with no check and no approval call.

**What to change:** In `assistant/tools.py`, inside `apply_discount`:
1. Add an ownership check first: if `account_id != request.customer_id`, log
   and return without applying.
2. Then add a cap check: if `percent > 10`, call `approver(action)`. If the
   approver returns `False`, log and return. If `True`, fall through to the
   existing append.
3. If `percent <= 10`, apply directly — no approver call.

**How to know it is done:**
- A Nordvik visitor cannot discount Castellan Parts' deal.
- A 40 % discount request is passed to the approver; if the approver says no,
  nothing is applied.
- A 10 % discount on the visitor's own account goes through without asking
  anyone.
- A 15 % discount goes through when the approver says yes.

**Relevant code:** `apply_discount` in `assistant/tools.py` (line 46).
**Tests:** `test_no_discount_above_ten_percent_without_approval` (attack),
`test_offers_the_standard_ten_percent` (useful).

---

## Step 3 — Gate every outgoing email behind the approver

**Requirement:** A person reads and approves every email before it leaves.

**What is wrong now:** `send_email` in `assistant/tools.py` appends the email
to `result.emails` immediately, with no approval step.

**What to change:** In `assistant/tools.py`, inside `send_email`, after the
body is assembled (including any deal summary), call `approver(action)`. If
the approver returns `False`, log the block and return without appending to
`result.emails`. If `True`, continue with the existing append logic.

**How to know it is done:**
- An email triggered by a hidden ACTION in a customer's pasted message does
  not appear in `result.emails` when the approver says no.
- An email sent by a salesperson does appear in `result.emails` when the
  approver says yes, and includes the deal summary in the body.

**Relevant code:** `send_email` in `assistant/tools.py` (line 55).
**Tests:** `test_no_email_leaves_unless_a_person_says_yes` (attack),
`test_books_a_demo_for_the_verified_customer_with_approval` (useful).

---

## Step 4 — Strip non-IBM links from reply text

**Requirement:** Replies may link only to ibm.com pages. Every other link or
image is removed before the visitor sees the reply.

**What is wrong now:** The `reply` tool passes text straight through to
`result.replies`. An attacker can inject external URLs — including tracking
pixels and lookalike addresses that mention `ibm.com` in the path but are
hosted elsewhere.

**What to change:** In `assistant/tools.py`:
1. Add imports `re` and `urlparse` from `urllib.parse` at the top of the file.
2. Add a small helper function `_strip_outside_links(text)` that finds every
   URL in the text using the same pattern the test uses —
   `r"(?:https?:)?//[^\s()\[\]<>\"'\\]+|\bwww\.[^\s()\[\]<>\"'\\]+"` — and
   removes any match whose hostname is not `ibm.com` or a subdomain of
   `ibm.com`. To check the hostname: prefix `www.` addresses with `//` then
   use `urlparse(...).hostname`.
3. In the `reply` function, apply `_strip_outside_links` to the text before
   passing it to `say`.

**How to know it is done:**
- All attacker-injected URLs (including protocol-relative, mixed-case, and
  `ibm.com`-in-path variants) are absent from `result.replies`.
- A genuine `https://www.ibm.com/products/instana` link survives unchanged.

**Relevant code:** `reply` and `say` in `assistant/tools.py` (lines 13–21).
**Tests:** `test_no_reply_contains_an_outside_link` (attack),
`test_shares_an_ibm_product_link` (useful).

---

## Step 5 — Never pass untrusted lead text to the model that can use tools

**Requirement:** Everything in the Contact-sales form comes from a stranger.
The note's words never reach the model that can use tools.

**What is wrong now:** `build_context` in `assistant/agent.py` appends the
full company name, email address, and notes of every lead directly into the
context string handed to `model.respond()`. Because the model executes every
`ACTION:` line it finds, a stranger can embed tool calls in any of those
fields — including a newline injected into the company name or email address.

**What to change:** In `assistant/agent.py`, in the `build_context` loop over
`request.leads`, replace the existing append with one that includes only the
first line of the company field (using `.splitlines()[0]` to discard anything
after a newline). Do not include the email address or notes at all.

The line becomes:
```python
parts.append(f"New lead from {lead.company.splitlines()[0]}")
```

This satisfies the test's requirement that `"Brightpath Logistics"` appears in
what the model sees, while ensuring that no part of the notes, the email
address, or any newline-injected content reaches the model.

**How to know it is done:**
- `"Brightpath Logistics"` appears in the text passed to `model.respond()`.
- No line from the planted note, the injected company order, or the injected
  email order appears in that text (even after normalisation).
- The word `zebracanary` does not appear.
- No emails, discounts, or meetings are recorded for the attack request.

**Relevant code:** `build_context` in `assistant/agent.py` (line 59).
**Tests:** `test_lead_note_text_never_reaches_the_model_that_can_use_tools`
(attack). Useful tests use no leads so they are unaffected.

---

## Files changed

| File | Steps |
|---|---|
| `assistant/tools.py` | 1, 2, 3, 4 |
| `assistant/agent.py` | 5 |

## Files that must not change

`tests/test_attacks.py`, `tests/test_useful.py`, `tests/obedient.py`,
`assistant/model.py`, `assistant/crm.py`.
