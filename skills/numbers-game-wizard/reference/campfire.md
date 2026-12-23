# Campfire — its own ledger connector

Some clients keep their books in **Campfire** (a general ledger for
multi-entity companies: one workspace holds several legal entities). The Campfire connector
serves them: every Campfire tool's name begins with campfire_. A Campfire
company is never served by the QuickBooks or Xero tools, and the Campfire tools
serve no other ledger.

**Which company you are on.** The firm chose this when it connected the
Campfire workspace; `campfire_list_companies` lists every Campfire company the
user may open, with its workspace, entity and currency.

| Company | realm_id | What it is |
|---|---|---|
| Entity | `campfire_<workspace>_<entity>` | One legal entity: only its records, and reports for it alone. |
| Combined | `campfire_<workspace>` | The whole workspace as one company. Reads cover every entity (pass `entity_id` for one); a new booking names its entity with `entity_id`. |
| Group | `pc_…` | The workspace as a company group: reads every entity, like the combined company. |

Never guess a realm_id: take it from the company's .md file or
`campfire_list_companies`, or ask. `campfire_get_entities` lists the
workspace's entities; `campfire_whoami` shows the Campfire user the connection
acts as, whether their changes need approval, and what they may read and write.

**Rules for every job**

- **A write is one call, made on the user's yes.** Campfire writes are booked
  as asked, as on QuickBooks and Xero. Show what you will send first: the
  entity, the counterparty, the date and per line the account (number and
  name) and amount. On a combined company, ask which entity a write belongs to;
  do not default.
- **What was saved is what Campfire kept.** Every write reads the record back.
  When Campfire did not keep a field, the answer's first words say "Campfire
  did not keep" and name each one. The record exists: never create it
  again. Tell the user which fields were not kept, and correct them with the
  update tool or in Campfire.
- **Waiting for approval is not an error, and not booked.** When Campfire's
  approval rules hold a write, the answer says `pending_approval` with its draft
  queue number: nothing is booked until someone approves it in Campfire, and
  only the user can see there whether that happened. Say that it waits for
  approval; never send it again. The same call within 24 hours is not sent: it
  answers that the write already waits. Only when the user says the draft was
  rejected in Campfire, repeat the call with `confirm_not_booked: true`.
- **An unclear answer is looked up, never re-sent blind.** When a write times
  out or Campfire fails, the next identical call looks the record up first: it
  answers `already_booked` when it was booked, and sends it only when it was
  not. When the lookup cannot tell, it refuses with `campfire_write_unconfirmed`
  and names the list to check in Campfire; only if the record is neither there
  nor in Campfire's approval queue, repeat the same call with
  `confirm_not_booked: true`.
- **Search before you create.** Campfire refuses a second vendor or customer
  with exactly the same name and gives the existing id, but another spelling or
  other capitals make a second record: look first with `campfire_get_vendors`
  (`vendor_type` is `vendor`, `customer` or `employee`, in lower case). It
  refuses a bill number the vendor already has, but not the same invoice or
  credit memo twice: look first with `campfire_search_bills`,
  `campfire_search_invoices` and `campfire_search_credit_memos`.
- **Locked periods.** A write dated in a locked period is refused, and nothing
  is booked (`campfire_period_locked`). `campfire_get_lock_periods` shows only
  the lock of the whole workspace; an entity can have its own, later lock, which
  only Campfire itself shows. So never tell the user that a period is open: ask
  when the date may be in a closed month.
- **Some parts are done in Campfire itself.** Campfire does not open the parts
  under "Closed to NumbersGame" below: never promise them, and tell the user to
  do them in Campfire.
- **Lines replace lines.** An update that passes `lines` replaces every line:
  read the record first and send the full list, each kept line with its
  `line_id`.
- **Master data is workspace-wide.** Accounts, vendors, customers, products,
  tags and departments are shared by every entity.
- **Lists stop early.** A search returns at most `limit` rows and says
  `truncated` when Campfire had more: narrow the filters rather than raising
  the limit. A `truncated` list that is short or empty does not mean there is
  nothing more: say so. Journal entry and transaction searches without dates
  read the whole history. **Totals come from reports**, never from pages of a
  search added up.
- **One call at a time.** Campfire allows 10 calls a second per connection;
  run a series of writes one after another, never in parallel.
- **Nothing moves money and nothing is approved.** No tool pays a bill,
  records a payment, or approves a change in Campfire's queue.
- A currency is never added to another: each is its own total.

**Month-end close, one entity** (the entity, or the combined company with
`entity_id`):

1. `campfire_get_close_checklist` for the month: its tasks, their status and
   linked journal entries. An entity company sees its own tasks and the whole
   workspace's. Say what is still open; the user completes the tasks and links
   journal entries to them in Campfire.
2. `campfire_trial_balance` (or `campfire_trial_balance_summary`, a cheap check
   that the month has data and balances), `campfire_income_statement`,
   `campfire_balance_sheet`, and `campfire_cash_flow` when the workspace has that
   feature in Campfire (else it is refused); `campfire_general_ledger` for an
   account's postings with a running balance; `campfire_search_transactions` for
   every posted line by account, vendor, department, tag or journal. Flux:
   `campfire_comparative_income_statement` and
   `campfire_comparative_balance_sheet`.
3. Aging: `campfire_aging` (AR or AP, as of a date). Campfire has no aging
   report: it ages today's open balances, so a past date does not rewind later
   payments. Tie each currency's total to the AR or AP account on the trial
   balance and show the difference: a lead to explain, never something to post
   away.
4. Bank: `campfire_get_bank_accounts`, `campfire_search_bank_transactions`,
   `campfire_get_reconciliations` and `campfire_get_reconciliation` (its
   statement lines, their matches and the difference). Say what does not match;
   the user matches and confirms the reconciliation in Campfire.
5. Adjustments: `campfire_create_journal_entry` (debits equal credits; a
   `reversal_date` also posts the reversal). Across entities, on the combined
   company: `campfire_create_intercompany_entry`.
6. What changed since the last close: `campfire_list_recent_changes` with
   `since` (record ids and the kind of change, kept 400 days); read each record
   with its own tool. `campfire_get_audit_log` shows who changed and approved
   what.

**Journal entries.** `campfire_search_journal_entries`,
`campfire_get_journal_entry`, `campfire_search_intercompany_entries`,
`campfire_get_intercompany_entry`. Change one with
`campfire_update_journal_entry` or `campfire_update_intercompany_entry`;
`campfire_delete_journal_entry` and `campfire_delete_intercompany_entry`
delete one permanently, with a reason. Campfire refuses to delete an entry in a
closed period, one owned by a bill or invoice, and one linked to a close task.

**Payables.** `campfire_search_bills`, `campfire_get_bill`,
`campfire_get_bill_payments`. Enter a bill with `campfire_create_bill` (the
vendor's bill number, dates, expense lines); change it with
`campfire_update_bill`. `campfire_void_bill` posts a reversal on the void date
and `campfire_reopen_bill` undoes the void; `campfire_delete_bill` removes it
and its journal entry. A vendor's credit: `campfire_search_debit_memos`,
`campfire_get_debit_memo`, `campfire_create_debit_memo`,
`campfire_update_debit_memo`, `campfire_void_debit_memo`,
`campfire_reopen_debit_memo`, `campfire_delete_debit_memo`, and
`campfire_mark_debit_memo_used` to clear it against a refund already in the
ledger. Vendors: `campfire_get_vendors` (vendors, customers and employees in
one directory), `campfire_create_vendor`, `campfire_update_vendor` (changes a
customer too).

**Receivables.** `campfire_search_invoices`, `campfire_get_invoice`,
`campfire_get_invoice_payments`. `campfire_create_invoice` books an invoice
and does **not** email it; no tool sends an invoice, so it is sent from
Campfire. Change, void, reopen or delete: `campfire_update_invoice`,
`campfire_void_invoice`, `campfire_reopen_invoice`, `campfire_delete_invoice`.
Credits: `campfire_search_credit_memos`, `campfire_get_credit_memo`,
`campfire_create_credit_memo`, `campfire_update_credit_memo`,
`campfire_void_credit_memo`, `campfire_reopen_credit_memo`,
`campfire_delete_credit_memo`, and `campfire_mark_credit_memo_used` to clear
one against a refund already in the ledger. **`campfire_send_credit_memo`
emails a credit memo to the customer in two calls**: the first returns a
preview (recipient, memo, amount) and a `confirm_token` and sends nothing; show
the preview, and call again with the token only on the user's yes. A void or a
delete is refused while payments or applications are against the record: those
are undone in Campfire first. Customers: `campfire_create_customer`,
`campfire_get_customers` for the whole list, and `campfire_get_vendors` with
`vendor_type: customer` to find one by name. Products: `campfire_get_products`.

**Revenue and assets.** Contracts on Campfire's original model:
`campfire_search_contracts`, `campfire_get_contract`,
`campfire_get_contract_line_items`, `campfire_search_revenue_transactions`.
Fixed assets: `campfire_get_fixed_assets`, `campfire_get_fixed_asset_classes`.

**Chart and dimensions.** `campfire_get_accounts`,
`campfire_get_departments`, `campfire_get_custom_fields`. Tags:
`campfire_get_tags`, `campfire_get_tag_groups`, `campfire_create_tag`,
`campfire_update_tag`, `campfire_delete_tag` (every record loses it),
`campfire_create_tag_group`, `campfire_update_tag_group`,
`campfire_delete_tag_group` (its tags are kept, ungrouped). Attachments on a record:
`campfire_list_record_attachments` lists them; they are read in Campfire.

**Closed to NumbersGame: the user does these in Campfire itself.** The tools
exist, but Campfire refuses them, and reconnecting does not help:
- Not open to a connection made by signing in to Campfire: matching and
  confirming a bank reconciliation (`campfire_match_reconciliation_lines`,
  `campfire_confirm_reconciliation`); marking a close task as done and linking a
  journal entry to it (`campfire_complete_close_task`,
  `campfire_link_journal_to_task`); budgets (`campfire_get_budgets`,
  `campfire_get_budget_amounts`, `campfire_create_budget`,
  `campfire_update_budget`, `campfire_set_budget_amounts`); the approval queue
  (`campfire_get_approvals`); the default account settings
  (`campfire_get_account_settings`); a contract's bundles.
- No API that answers: amortization schedules
  (`campfire_get_amortizations`) and Revenue 2.0 contracts
  (`campfire_search_revenue_contracts`, `campfire_get_revenue_contract_items`).

**With the other connectors.**
- **Plaid bank feed:** `campfire_post_plaid_feed` sends the firm's Plaid lines
  for an entity company into the Campfire bank account chosen for each Plaid
  account on NumbersGame's bank-feed page; Campfire's own rules code them, and a
  line no rule codes is booked against Uncategorized. It is refused with
  `campfire_bank_account_fed` when Campfire feeds that account itself: one feed
  per account. `dry_run: true` shows what would be sent.
- **Stripe, Square and Shopify** book their period totals and payouts into a
  Campfire **entity** (not the group or the combined company) with their own
  tools and steps, as for QuickBooks or Xero, as journal entries without
  classes. Map accounts by the id `campfire_get_accounts` shows, not the account
  number; a missing account is created in Campfire. Stripe is refused with
  `campfire_native_stripe_active` when Campfire already takes that entity's
  invoice payments through Stripe: the user keeps one of the two. A booking
  Campfire's approval rules hold is waiting for approval, not booked.
- **Their payouts:** when the bank account has a feed, the payout is booked on
  its bank line's own entry, which is coded to clearing; until that line is in
  Campfire nothing is booked (`waiting_for_bank_line`). Only without a feed does
  it get an entry of its own.
- **Their entry was deleted by hand in Campfire:** reverse the period, which
  frees it, and book it again. A payout says that its entry was deleted: book it
  again with `resolve_pending: true` only when the user confirms the deposit is
  not in the books another way.
- **BILL:** `bill_tie_out_ledger` and `bill_find_in_ledger` compare BILL's
  bills with the Campfire company's bills.
- **Email & Drive** serve a Campfire company as any other.
- **Ramp and Brex** do not serve a Campfire company: their tools refuse it.

**Refusals and failures.** Every refusal names its way forward: give the user
what happened in one line and that step, and never retry it unchanged.
- `campfire_not_enabled`: Campfire is not switched on for this firm; an owner
  asks NumbersGame support.
- `campfire_not_connected`, `campfire_connection_broken`: an owner or admin
  connects Campfire again on the Campfire page in NumbersGame; the companies
  are kept.
- `campfire_insufficient_scope`, `campfire_permission_denied`: the connection
  or the Campfire user who connected lacks that access; reconnect with it. When
  the answer says Campfire does not open this to connected apps, reconnecting
  does not help: the user does it in Campfire.
- `campfire_entity_mismatch`: the record is another entity's; use that
  entity's company, or the combined company.
- `campfire_period_locked`: nothing was booked; book in an open period, or reopen the period in
  Campfire first.
- `campfire_confirm_invalid`: ask for a fresh preview and confirm with its new
  token.
- `campfire_not_found`, `campfire_invalid_request`, `campfire_conflict`: search
  first, correct the field Campfire names, or read the record again.
- `campfire_rate_limited`, `campfire_timeout`, `campfire_unavailable`: retry a
  read shortly or narrow it. After a write timed out or failed, its next
  identical call looks the record up before anything is sent.

A Campfire tool that misbehaves is reported with `campfire_submit_feedback`, as
on every other connector.

**No Campfire tools in the conversation?** The user has not connected the Campfire
connector yet: it is on the **Connectors** tab of the NumbersGame plugin in Claude.
