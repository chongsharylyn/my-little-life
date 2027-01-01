My Little Life V3.0.2 — Smart payment drafts and spending breakdown
Base: V3.0.1. Keep the same website origin and export an encrypted backup first.
Upload the five app files (index.html, sw.js, manifest.json, icon-192.png,
icon-512.png) to the existing GitHub Pages repository; README is optional.

Finance > Quick Expense: + opens manual entry; Record Later stores a draft.
For split payments, enter total paid and personal portion when known.
The personal portion only is saved to the historical expense ledger.
Pending Reimbursements: record each partial repayment; these are not income.
Payment History: edit / remove linked payments, undo a repayment if necessary.
Spending Breakdown defaults to collapsed; 14 / 30 / 90 days vs equivalent
preceding periods, based only on recorded expenses. Category details include
original expense data, including individually recorded smaller categories.
Monthly Check-in Simple Mode calculation is unchanged. Cross-month shared
payments may affect estimated cash flow; reconcile unpaid reimbursements
when interpreting results. Include e-wallet balances consistently.

iPhone Shortcuts integration — configuration required on the iPhone:
Apple Wallet transaction automation: select desired card, then make a Text
action containing JSON using the available transaction variables. Example:
{"date":"2027-01-01","merchant":"Cafe","method":"Apple Pay","total":100}
Use a formatted current date yyyy-MM-dd; insert actual merchant/amount if
available. Add Copy to Clipboard and Open App or Show Notification.
For TNG / banks use App Is Closed + Choose from Menu (payment? yes/no),
Ask for Input if amount is unknown, Text JSON, Copy to Clipboard.
The PWA cannot read other apps' push notifications or auto-save from clipboard.
Open My Little Life > Finance > Paste payment / Split result > paste >
Preview > Record Now or Record Later. For record later without opening
the PWA, use iOS Reminders or a local Shortcuts file; clipboard can be overwritten.
Test a small transaction first. Do not use card numbers, OTPs or login details.

My Little Split: after calculating, paste the personal share manually in
a pending payment, or use the same JSON with "mine":15 (and matching date
and total; if one matching pending draft exists, the app asks to update it).
For example {"date":"2027-01-01","merchant":"Cafe","method":"Apple Pay","total":100,"mine":15}.
A native export button in My Little Split is not included in this Life update.
