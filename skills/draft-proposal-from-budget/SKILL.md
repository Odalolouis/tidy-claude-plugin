---
name: draft-proposal-from-budget
description: Draft a Tidy proposal from a bid's budget. Reads the priced budget, puts its assemblies on a draft proposal (or builds selected lines by hand), sets terms, and sends it only when the user asks. Use when the user says "draft the proposal from the budget", "turn this budget into a quote", or "build the proposal lines for this bid".
---

# Draft a proposal from a budget

Uses the plugin's `tidy` connector. Everything runs on Tidy's server, so no Tidy tab needs to be
open. Sending is a separate step the user asks for: `send_proposal` emails every client on the
project their own PDF, so never send on your own.

Tools that change something take a `summary`: one plain sentence naming the project, shown to the
user on the approval prompt. Never put a tool name in it.

## Sequence

1. `mcp_whoami`, then `search_bids` for the bid (or `resolve_agent_token` when the user pasted a
   Tidy token).
2. **Read the money** with `get_budget_rollup(bid_id)`: the cost subtotal, markup, sell total,
   the four per-type margins (material, labour, equipment, subcontract) and every live assembly
   with its cost, margin and sell. A bid can carry several budgets; `budgets` lists them, and
   without `budget_id` you get the working budget. Ask the user which one when it is unclear.
   `list_budget(bid_id)` adds each line's quantity, components and quote status.
3. **Find the proposal** with `get_proposal(bid_id)`. One proposal goes to every client on the
   project; never make one per client. Only the latest unsent revision can be edited
   (`lock_reason` null and `is_latest` true). `create_proposal(bid_id)` only when none exists or
   the user asks for another one (an alternate, for example).
4. **Put the budget on the proposal.**
   - Whole budget (the usual case): `push_assemblies_to_proposal(bid_id, summary)`. It puts every
     live assembly on the draft as one line at its type's margin and leaves hand-added lines
     alone. If assemblies the agent wrote are still unreviewed, Tidy asks the user to review them
     in this chat first; an `approval_needed` answer means nothing was pushed yet, so follow its
     `next_step`. Never mark assemblies reviewed yourself to get past it.
   - Selected lines or a hand-built proposal: `add_proposal_line_item(bid_id, proposal_id,
     line_item)` per line, with a `scope_category_key` and `unit_code` from `get_proposal`'s
     configured scope categories (never a code from memory). `amounts` are TOTAL costs per cost
     bucket, never unit rates. When a price is unknown, leave `amounts` out and tell the user
     the line is unpriced.
5. **Header**: `update_proposal(bid_id, proposal_id, expected_updated_at, patch)` for
   `valid_until`, `terms`, `inclusions`, `exclusions` or `display_mode` (`itemized` or
   `lump_sum`) the user gives you. `get_proposal_defaults` shows the company's standard wording.
   A `conflict` answer means someone changed it: read again and retry.
6. **Report** by calling `get_proposal` last: the proposal and revision, the line count and total,
   what you left out, and that it is still a DRAFT the estimator can review in Tidy. Offer to send
   it.

## Sending, only when the user asks

1. `get_proposal` for the latest revision's `id` and `updated_at`.
2. `send_proposal(..., preview_only: true)` returns every email, PDF name and attachment. Show the
   user the revision, the total and the recipients.
3. Only on the user's word, call `send_proposal` again without `preview_only`. Add CC, BCC or
   attachments only when the user named them. Outcome `partial` or `unconfirmed` means check
   delivery before any retry. Never call it twice for one send.

## Rules

- Price only accepted takeoff quantities. A measurement still marked as a proposal is not
  measured work.
- Never round silently. Use the totals the tools return and say how you rounded anything you
  computed.
- `permission_required`, `blocked`, `disabled` and `locked` are answers. Report them and stop.
