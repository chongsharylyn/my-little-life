My Little Life — V3.0.1 Smart Life
Base: MyLittleLife V2.4.15 (offline PWA)

UPDATE
1. In the currently installed app: Settings > Export encrypted backup.
   Keep the JSON backup and your password somewhere safe.
2. Unzip this archive. Replace index.html, sw.js, manifest.json, icon-192.png,
   icon-512.png in the SAME existing hosting repository/folder and commit.
3. Keep the same website URL/origin and browser profile. Do not delete the
   installed PWA, clear website data or switch the host before backing up.
4. Open the updated site online, wait for the service worker update, close and
   reopen the app. Settings shows V3.0. Check your actual historical records.
   If needed use the existing encrypted backup import after preview.
5. Local monthly / pre-upgrade checkpoints are best-effort, limited by browser
   storage; a downloaded encrypted backup is the reliable portable copy.

SMART IMPORT
Fitness > Find My Food > Smart / Batch Import.
Paste JSON. Preview each entry, choose whether to log it and/or save it
to Food Database, choose a category, and confirm. Exact duplicate logged
meals are skipped. Use Repeat meal or Food History for intentional copies.
Default nutrition values are PER 100g. Example:
{"name":"Penang Hokkien Mee","weight":350,"weightType":"cooked","kcal":128.6,"protein":6,"carbs":17.14,"fat":4,"servingWeight":350,"servingUnit":"Bowl","meal":"Lunch"}
For multiple meals, paste a JSON array of these objects; include date
as YYYY-MM-DD on each row. If missing, current selected date and meal are used.
Instead of per-100g values, provide:
{"name":"Example packaged snack","weight":38,"servingWeight":38,"servingUnit":"Pack","perServing":{"kcal":186,"protein":2.9,"carbs":23.6,"fat":8.9}}
The app converts perServing to per100g internally.

FINANCE — SIMPLE MODE
Each month update on one consistent payday-cycle checkpoint.
Include all cash, bank, deposit/savings/e-wallet balances in the same scope.
Enter income received between snapshots, total credit card outstanding
(including unbilled spend), and signed net non-spending outflow to investments
or excluded accounts. Transfers between included accounts need no entry.
Mark commitments paid or already included in card debt. The card-bill list
is for planning, paid status and reminders; it does not add spending twice.
Available balance is cash minus total card debt, remaining monthly commitments
and reserved savings as recorded in the snapshot. It is an indicative figure,
not a real-time bank balance.
Spending = previous cash - previous credit card debt + income
           - current cash + current credit card debt - net non-spending outflow.
Example: 3,200 -> 3,900 = +700, +21.875%.
First confirmed check-in is the baseline; two consecutive confirmed snapshots
give one period; three give one month-to-month comparison. For safety, older
snapshots are retained but need confirmation (edit in Monthly Comparison).
If months or account scope are missing/inconsistent, or implied spend is
negative, the app does not create an unreliable alert.
Settings default to increase > RM200 OR >10%, or above saved budget.
Review items explain the additional amount only; they never add a second
expense. A prior three-period average is shown when enough data exists.
Legacy daily ledger is retained in Historical ledger & optional tools.
Tax claims can be linked manually to ledger expenses or saved review reasons;
verify actual eligibility and official YA limits. CSV shows records and receipt
attachment status; old year rules are preserved.

OTHER CHANGES
Customizable home dashboard, global quick add, remembered food category with
automatic collapse, recent/repeat meal, servings, compact controls, undo,
weekly logged-protein chart, wishlist priorities and actual vs estimate,
Butter weight records and care summary, existing car / home / health reminders,
tax CSV export, encrypted local checkpoint and restore preview.
Existing encryption, Face ID/passkey, language toggle and offline cache are
retained. New functionality is local; no paid AI or new network service.

VALIDATION
JavaScript syntax checked. Simulated-data tests passed for app render paths,
legacy food/tax preservation, import conversion, duplicate suppression,
save-only, and snapshot/spending/repaid-card computation.
A live iOS/Safari or real-device install was not tested in this environment.
Please check your backup and your first real check-in before relying on it.

V3.0.1: Smart Import uses equal-width/equal-height Date and Meal controls and editable food names; renamed entries are used in both diary and custom food database.
