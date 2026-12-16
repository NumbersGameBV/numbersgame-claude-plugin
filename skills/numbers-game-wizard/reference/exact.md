# Exact Online — its own ledger connector

Some clients, mostly in the Netherlands and Belgium, keep their books in
**Exact Online**. The Exact Online connector serves them: every Exact tool's
name begins with exact_. An Exact company is never served by the QuickBooks or
Xero tools, and the Exact tools serve no other ledger.

**Which company you are on.** One NumbersGame company is one Exact
administration (Exact also calls it a division). Its realm_id is
`exact_<country>_<administration number>`, the country `nl` or `be`, for
example `exact_nl_1234567`: the same number on the other country site is a
different administration. `exact_list_companies` lists every Exact company the
user may open, with its administration, number, country and status;
`exact_get_administration` gives the administration's name, country, base
currency, start date and status. Never guess a realm_id: take it from the
company's .md file or `exact_list_companies`, or ask. Every call reads and
writes only the administration linked to that company.

**Connecting** is done in NumbersGame, not here: an owner or admin opens the
**Exact Online** page (/app/exact), signs in to Exact Online on the country
site the clients are in, and ticks the administrations that become companies.
One Exact login, an accountant's, can reach many clients' administrations; an
administration left unticked is never read. NumbersGame renews each connection
before it lapses, so an unused one stays connected.

**Rules for every job**

- **A write is one call, made on the user's yes.** Exact writes are booked as
  asked, as on QuickBooks and Xero. Show what you will send first: the
  relation, the journal, and per line the G/L account (code and name), the
  amount and the VAT code.
- **Search before you create.** Exact does not stop a duplicate: a second
  relation with the same name, or a second booking of the same invoice, is
  saved. Look first: `exact_search_relations`, `exact_search_sales_entries`,
  and `exact_search_purchase_entries` for the same supplier and invoice number.
- **What was saved is what Exact kept.** Every write reads the record back.
  `kept_as_sent: true` means Exact kept every field that was sent. Otherwise
  the result's first words name each field Exact did not keep, and `dropped`
  lists what was sent and what Exact kept. The record exists: never create it
  again. Tell the user which fields were not kept, and correct them with the
  update tool or in Exact Online.
- **A write that failed may still exist.** When a result says Exact answered
  without an id, or the record could not be read back, or the call timed out,
  search for the record before writing again. Never send a refused write
  again unchanged.
- **A booked entry is corrected, never deleted.** No tool deletes or reverses
  one: a correction is a new entry, and a processed sales invoice is corrected
  with a credit invoice.
- **Codes.** Writes take Exact's codes or ids: G/L accounts from
  `exact_search_gl_accounts`, VAT codes from `exact_list_vat_codes`, journals
  from `exact_list_journals`, items from `exact_search_items`, cost centers and
  cost units from `exact_list_cost_centers` and `exact_list_cost_units`,
  warehouses from `exact_list_warehouses`, employees (by employee number) from
  `exact_list_employees`. An unknown or ambiguous code is refused before
  anything reaches Exact.
- **Dates.** Exact refuses a date for which the administration has no
  financial period; `exact_list_financial_periods` shows the years and periods
  that exist.
- **Amounts.** Sales and purchase entry lines are excluding VAT: Exact adds the
  VAT from each line's VAT code. Journal entry lines are signed, positive debit
  and negative credit, and must sum to zero. Reports are debit positive, so
  revenue is negative on the profit and loss; its result is positive for a
  profit.
- **One call at a time.** Exact allows 60 calls a minute and 5,000 a day per
  administration, shared by everyone who reaches it through NumbersGame. Run a
  series of writes one after another, never in parallel. A search returns at
  most `limit` rows (default 60) and says `truncated` when Exact had more:
  narrow the filters rather than raising the limit. **Totals come from
  reports**, never from pages of a search added up.
- **Nothing moves money.** No tool pays, collects or sets up a direct debit. A
  sales invoice is e-mailed to the customer only when
  `exact_process_sales_invoice` is called with `send_email: true`, and only when
  the user asked for that.
- Results keep Exact's own field names (`InvoiceNumber`, `AmountDC`) and
  status numbers; each tool's description says what the numbers mean. Use the
  Dutch terms the tools give (grootboekrekening, dagboek, relatie) when the
  user writes in Dutch.

**Entry status.** Sales, purchase and general journal entries are open (20)
or processed (50); 5 is rejected. Open entries count in the reports. Whether a
new entry is kept open or processed is Exact's: the entry's search result shows
its status, so report the status Exact shows and do not promise either.

**Month-end close, one administration**

1. `exact_list_financial_periods`: the dates of the period.
2. `exact_trial_balance` for the year up to the period. It says `balanced` and
   the difference: report a difference, never post it away. When
   `opening_balance_included` is false, the previous year is not closed in
   Exact, so the balance sheet accounts carry no opening balance: say so.
3. `exact_profit_and_loss` and `exact_balance_sheet` for the period;
   `exact_general_ledger` for one account's movements with a running balance
   (up to 600 lines; when `truncated`, it gives no closing balance);
   `exact_search_transaction_lines` for every booked line by account, relation,
   journal, period or dates.
4. Receivables and payables: `exact_list_receivables` (today as
   `due_on_or_before` for what is overdue), `exact_list_payables`,
   `exact_ar_aging` and `exact_ap_aging` (Exact's own age groups, by due date).
   Tie each total to the receivables or payables account on the trial balance
   at the same date and show any difference.
5. Bank and cash: `exact_search_bank_entries` shows the booked bank lines and
   what each was booked to (`kind: cash` for the cash book). Statements are
   imported and matched in Exact Online itself.
6. Adjustments: `exact_create_journal_entry` in a general journal (type 90 in
   `exact_list_journals`). What is booked there already:
   `exact_search_journal_entries` and `exact_get_journal_entry`.

**Sales.** An invoice made in Exact: `exact_create_sales_invoice` creates it
open (status 20), not booked and not sent; its lines are items with quantities,
priced at the item's sales price unless a line gives `unit_price`.
`exact_update_sales_invoice` changes an open invoice's header; its lines are
changed in Exact Online. `exact_process_sales_invoice` books it as a sales entry
and makes its PDF: it becomes status 50 and can no longer be changed. A customer
invoice made outside Exact is booked with `exact_create_sales_entry` in a sales
journal instead. Reading: `exact_search_sales_invoices` and
`exact_get_sales_invoice` (the documents: 10 draft, 20 open, 50 processed),
`exact_search_sales_entries` and `exact_get_sales_entry` (the bookings).
Whether an invoice is paid is in `exact_list_receivables`, not on the invoice.

**Purchases.** `exact_create_purchase_entry` books a supplier invoice in a
purchase journal, with the invoice number as `your_ref`. Reading:
`exact_search_purchase_entries`, `exact_get_purchase_entry`,
`exact_list_payables`. `exact_search_documents` shows which scanned invoice or
other document belongs to which relation and entry; it does not return the file.

**Relations, items and the chart.** One Exact relation can be both a customer
and a supplier. `exact_search_relations`, `exact_get_relation`,
`exact_search_contacts`; `exact_create_relation`, `exact_update_relation`,
`exact_create_contact`. Items: `exact_search_items`, `exact_create_item`,
`exact_update_item`. **These two never set an item's sales price**: Exact keeps
it in the item's price list, so it is set in Exact Online, or given on each
invoice or order line. `exact_create_item` with `time_item: true` makes an hour
type, the only kind of item hours are booked on; Exact then requires an hour
unit as `unit`. `exact_create_gl_account` creates a G/L account. Reference:
`exact_list_payment_conditions`.

**Quotations, orders, projects and hours.** Updates to a quotation or an order
change its header only; lines are changed in Exact Online.
- Quotations: `exact_search_quotations`, `exact_create_quotation` (a draft,
  nothing sent), `exact_update_quotation`, `exact_accept_quotation` (can have
  Exact create a sales order or an open sales invoice from it),
  `exact_reject_quotation`.
- Sales orders: `exact_search_sales_orders`, `exact_create_sales_order`,
  `exact_update_sales_order`. Nothing is booked until the order is delivered
  and invoiced in Exact.
- Purchase orders: `exact_search_purchase_orders`,
  `exact_create_purchase_order`, `exact_update_purchase_order`. Exact accepts
  only items linked to that supplier (the item's supplier list in Exact).
- A new order uses the administration's main warehouse unless `warehouse`
  names another from `exact_list_warehouses`.
- Projects: `exact_search_projects`, `exact_create_project`,
  `exact_update_project`.
- Hours: `exact_search_time_entries`; `exact_create_time_entry` registers a
  draft for an employee, who must be named (employee number, code or id from
  `exact_list_employees`; there is no default). Exact books hours only on an
  item marked as time (`IsTime` in `exact_search_items`), only once the project
  has started, and only on a date with a financial period.
  `exact_update_time_entry` changes a draft, not an approved one. Approval and
  invoicing are done in Exact.

**Not on an Exact company**, so say so and name where it is done:
- deleting or reversing a booked entry, payments and direct debits, payroll,
  subscriptions and price lists: in Exact Online;
- uploading or attaching a document: in Exact Online;
- booking or matching bank lines: in Exact Online. The NumbersGame bank feed
  and the Stripe, Square and Shopify bookings do not serve Exact companies;
- consolidated reports and intercompany work across a company group: those
  serve QuickBooks and Xero companies. Read each Exact company on its own.

**Refusals and failures.** Every refusal names its way forward: give the user
what happened in one line and that step, and never retry it unchanged (Exact
blocks access for an hour after ten refused calls of one kind in an hour).
- `exact_not_enabled`: Exact Online is not switched on for this firm; an
  owner asks NumbersGame support.
- `exact_not_connected`, `exact_auth_expired`: an owner or admin connects
  Exact Online again in NumbersGame; the companies are kept.
- `exact_permission_denied`: the Exact user who connected lacks the right, the
  administration is blocked or archived, or the client's Exact package does not
  include that function. A missing package is the client's to add in Exact.
- `exact_not_found`: search first and use an id from the results.
- `exact_invalid_request`: correct the field Exact's message names (often in
  Dutch), then send it once more.
- `exact_rate_limited`: wait a minute, or narrow the query; the daily
  allowance resets the next day.
- `exact_timeout`, `exact_unavailable`: retry a read shortly; before a write is
  sent again, search for it.
- `exact_division_mismatch`: the result was discarded; reconnect Exact Online
  and report it to NumbersGame support.

An Exact tool that misbehaves is reported with `exact_submit_feedback`, as on
every other connector.

**No Exact tools in the conversation?** The user has not connected the Exact Online
connector yet: it is on the **Connectors** tab of the NumbersGame plugin in Claude.
