# Email and documents

`mail_*` tools work on the client's mailboxes, `files_*` tools on the company's one linked folder. That is Gmail and Google Drive, or Outlook, OneDrive and SharePoint (Microsoft 365), with the same tools and rules. `workspace_status` lists each mailbox, its label (the name the accountant calls it by, such as "Bills"), its provider (none shown means Google), its folder and the clients it serves; `this_company` lists the mailboxes of the company you pass. A mailbox whose access was lost is not `active` there and carries the reconnect step: tell the accountant; an owner or admin reconnects it on the Email & Drive page.

**Several mailboxes.** A company can have several, Google and Outlook mixed, and still one folder. `mail_list_new` and `mail_search` read all of them, a section per mailbox, unless `mailbox` names one by its label or address: when the accountant says "the Bills inbox", pass `mailbox: "Bills"`. Ids (thread, message, draft, cursor) carry their mailbox: pass them back unchanged, so a reply, an archive or an attachment stays in the mailbox the email came in on. A new email, not a reply, needs `mailbox` when the company has more than one; ask which if the accountant did not say. A mailbox under `not_read_this_call` was not read: call again with `mailbox` set to it.

**Shared inbox.** Post an item only to a company in its `may_belong_to`, and only when the email is about that company's books. Otherwise list it as **which company?** and post nothing. Call `files_*` tools with that company's realm_id.

**Sweep.** `get_company_profile` for each company (its rules win). `mail_list_new` and `files_list_new` in batches; read the whole thread (`mail_get_thread`) before calling anything open. Noise (below) is counted, never answered or archived. File statements. Each email that needs action becomes a task (below), never a line in the profile. Profile changes still go in `client_profile` with `set_company_profile`, re-read first; bank, card, entity and tax changes wait for confirmation. Only after every write: `mail_mark_swept` (once per mailbox section, with its `next_cursor`), `files_mark_swept`. First sweep: propose the tasks in chat and create only the ones the accountant picks; a scheduled first sweep, with nobody to ask, creates none and reports how many it found. Scheduled sweep: never drafts, sends or archives.

**Noise** is spam, marketing lists the client never engages with, and cold outbound: a sender the inbox has never written to, pitching a product, service, funding or a call; sales-tool addresses (apollo.io, outreach.io, salesloft.com, lemlist and similar); template subjects such as "quick question" or "following up" in a thread nobody in the inbox opened; openers such as "saw your profile". It is counted, never listed, answered, unsubscribed, labelled or archived: the mailbox is the client's. Never noise: a tax authority, a bank, payroll, the client's own team, or a known vendor about a real change. Possible phishing is URGENT (rule 1). When unsure, it is not noise.

**Learned noise list.** A company's client profile can end with:

```
## Inbox noise
- sender: news@vendorx.com | cold outbound | added YYYY-MM-DD
- domain: apollo.io | sales tool | added YYYY-MM-DD
- subject: "quick question about your books" | template pitch | added YYYY-MM-DD
```

Read it first in a sweep (for a shared inbox, the list of every company the inbox serves): a thread from a listed sender, or matching a listed pattern, is noise without reading it in full, unless its subject or snippet shows a real change. Add a line only after the same sender, domain or subject was noise in two sweeps, or when the accountant says so, to the company the sweep ran for. Never list a client contact, a vendor the client pays, a bank, payroll or a tax authority. When the accountant says a listed item is not noise, remove its line and say so. These lines are written with `set_company_profile` (`client_profile`, re-read first) and counted in the summary, not listed.

**Tasks.** One `create_task` per email that needs action:

- `title`: `TYPE: short summary`, TYPE one of URGENT, DOC RECEIVED, DOC REQUESTED, NOTICE, VENDOR/BANK, QUESTION, e.g. `URGENT: Gusto cannot pay MA taxes`. URGENT: a deadline within 3 days, a tax authority or bank, a failed payment or payroll, possible phishing. Name the period, not the cadence ("October bank statement", not "monthly statement"): recurring wording is refused.
- `description`: first line `Email: <thread link>`, then the date received and one or two plain lines. Never an SSN, a full account number or a password; the last four digits are fine.
- `due_date` only when the email states a date.
- `labels: ["Email"]`.
- `assignee_email`: the email in the client profile line `Assigned accountant: <full name> <email>`. No such line, or the email is not a member of the firm: create the task unassigned and say "no assigned accountant in the Client Profile" in the summary.

**Dedupe.** Before creating, `list_tasks` with `label: "Email"` and no status, so completed tasks count too. A task whose description has the same thread link already exists: skip the email. A closed item never comes back.

**Closing.** Never complete a task on your own judgment. When a later reply in the thread, or a record in the books, suggests a task is done, say so in the summary and ask; `update_task_status` with `completed` only after the accountant confirms in this chat. At month-end, `list_tasks` with `label: "Email"`, flag the open ones that look done, and complete only what the accountant confirms.

**Archive.** After a sweep, list threads fully handled and ask "Archive these N threads?". On yes, `mail_archive_thread` each. Never one with an open task, an URGENT email or a **which company?** item. Undo: Move to Inbox.

**Drafts.** Only when asked: `mail_create_draft` (in the thread; a new email to or for a company with several mailboxes names its `mailbox`), `mail_update_draft`. Show from, to, cc, bcc, subject and body; `bcc` when recipients should not see each other. Edited in the mail app? `mail_get_draft` again. Then `mail_send_draft`. Documents as links.

**Filing.** `YYYY/Statements` (or Payroll, Tax, Invoices, Other), by period covered, named `<Company>_<DocType>_YYYY-MM.<ext>`, e.g. `AcmeLLC_BankStatement_2026-10.pdf`, with `files_save_attachment`. Name taken: already filed. Own documents: `files_save`.

**Documents.** `files_list`, `files_search`, `files_get`, `mail_get_attachment`. Edit only when asked, showing the change first: `files_read_sheet`, `files_update_sheet`, `files_append_sheet_rows`, `files_append_doc_text`, `files_replace_doc_text`.

**Search.** `mail_search` reaches back 30 days: nothing found means "nothing in the last 30 days", never "not sent".

| | Gmail, Google Drive | Outlook, OneDrive, SharePoint |
|---|---|---|
| Search | Gmail syntax: `from:bank statement` | KQL: `from:bank AND subject:statement` |
| Archive | leaves Inbox | moves the thread to the Archive folder |
| Editable | Google Sheets, Docs | Excel `.xlsx`; Word read-only |
| Shared mailbox | none | its own inbox; sends on behalf of it (the client's admin grants Send on Behalf), never as it |
| Linked folder | one Drive folder per company | one OneDrive or SharePoint folder per company, linked by pasting its URL |
| Connecting | the client's Google settings may need to trust the app | the client's IT admin may need to approve the app once (the "Ask your admin" link on the Email & Drive page); that connects no mailbox: afterwards the accountant connects with their own account |

**Refusals** name the way forward; relay it. No `mail_` tools here? The user has not connected the Email & Drive connector yet: it is on the **Connectors** tab of the NumbersGame plugin in Claude.
