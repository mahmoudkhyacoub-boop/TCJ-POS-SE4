# Trend Center Jordan V131 Audit-Fixed Release

This release contains the audited fixes applied to the V130 source.

## Applied fixes

- Generic maintenance, transfer, expense, and internal-transfer deletion now reverses linked journal entries before deleting the operational row.
- Maintenance and transfer edit dialogs reverse the previous entry and repost the updated row.
- Maintenance part cost is posted to `MAINTENANCE_COGS` and `MAINTENANCE_INVENTORY` and report totals read the ledger account.
- An idempotent startup repair backfills maintenance costs already present in old databases but missing from the central journal.
- Cash reconciliation uses the locked financial-cycle opening balances and includes movements from the cycle start through the selected day, instead of using only the daily movement or a separate stale setting.
- Fixed a critical orphan-cleanup bug: managed journals were previously checked against every operation table, so a valid maintenance or transfer journal could be voided while scanning an unrelated table. Managed entries are now matched only to their own table prefix.
- Reports synchronize maintenance internal costs at report time and use the operational maintenance cost as a guarded fallback, preventing a displayed cost from remaining at 0.00.
- Reconciliation cash is calculated from active operational movements, including cash sales, cash maintenance, transfer settlement, paid cash expenses, cash-funded purchases, and internal cash transfers.
- Arabic owner/external-capital funding labels are recognized consistently so externally funded purchases are not misclassified as shop cash.
- Fixed duplicate visible totals caused by summing historical journal reposts for the same operation. The operational reports now aggregate each active operation row exactly once for sales, maintenance, transfers, expenses, and purchases; the journal remains the audit trail.
- Maintenance revenue is now read once from the maintenance operation table, preventing a single 15.00 JOD service from appearing as 30.00 JOD when old duplicate journal rows exist.
- Period purchase value remains `quantity × unit cost`; current inventory value is explicitly calculated from current product stock and is not the same metric as purchases during the period.
- Daily cash count now uses the amount entered in the daily opening-cash field, stored under a date-specific key, then adds only active cash movements for that day. A locked financial-cycle opening balance no longer overrides the user's daily count.
- Financial-position current snapshots now start from the saved baseline values and add active ledger movements from the baseline date through the snapshot date; the baseline record itself remains unchanged.
- Maintenance parts remain in `maintenance_parts` and are not deducted from or included in the sale-goods `products` inventory valuation. Maintenance cost is reported as a service cost without changing the sale-goods stock balance.
- The no-barcode purchase flow now creates a new product with zero stock and lets the subsequent purchase registration add the entered quantity once. The inventory-definition flow still records its opening quantity once.
- Purchase funding now resolves both canonical and right-to-left reshaped Arabic combobox labels. Cash is used only for `صندوق المحل (نقدي)`; `مساهمة رأس مال (مالك/شركاء)` posts to `OWNER_EQUITY`; and `ذمم موردين (بالدين)` posts to `AP` and creates the supplier-debt record without reducing cash.
- BANK and CLIQ are unified as one liquidity asset. New CLIQ payments post to `BANK`; legacy `CLIQ` journal rows are included in bank movement calculations for compatibility, while the UI keeps CLIQ as a payment-channel detail and excludes it from liquidity totals to prevent double counting.
- Passwords use salted PBKDF2-SHA256 hashes. Legacy plaintext users are upgraded after successful login.
- The default administrator is inserted only when absent and is no longer reset on every startup.
- The hardcoded maintenance-parts password dialog was removed; access is controlled by the authenticated administrator role.
- Debt creation, debt payment, and expense editing roll back failed transactions.
- Existing SQLite databases remain usable; schema changes use additive migrations.

## Independent Device Service Register

- Implemented the approved independent button `سجل استلام وتسليم الأجهزة` in both employee and manager navigation areas. The existing `قسم الصيانة` button and legacy maintenance handlers were not changed or connected.
- Added isolated operational tables for standalone technician names, service orders, and service-register audit events.
- Added employee intake and handover windows for phones, tablets, computers, laptops, PlayStations, and controllers with device-specific checklists, customer details, notes, accessories, and received/delivered dates.
- Added manager-only technician administration, technician assignment, order editing, service price and part-cost fields, and period/technician inquiry with informational 50/50 share calculations.
- Confirmed that the new register does not create accounting journal entries, cash movements, inventory changes, debts, or changes to existing maintenance, financial, or profit reports.
- Added Arabic RTL PNG intake and handover contracts stored beside the active database under `service_register_documents`.

- Added a separate navigation button named `سجل استلام وتسليم الأجهزة` in both employee and manager dashboards. The legacy `قسم الصيانة` button and its handlers remain unchanged.
- Added isolated operational tables: `service_register_orders`, `service_register_technicians`, and `service_register_audit`.
- Employees can record customer/device intake, device-specific checklists, notes, accessories, and handover. Employees cannot select or manage technicians and cannot see service price, part cost, or profit fields.
- Managers can create, activate/deactivate standalone technician names, assign technicians, edit service status, price, part cost, and view period/technician inquiry summaries.
- The inquiry calculates informational values only: service price, part cost, theoretical profit, technician share, and shop share. These values do not create journal entries, cash movements, inventory movements, debts, or changes to existing financial reports.
- Intake and handover documents are generated as Arabic RTL PNG files under `service_register_documents` beside the active database.
- The Windows workflows include the navigation icons and verify the new schema and UI markers before building the EXE.

## Latest service-register refinements

- Replaced `تحديث السجل` with `البحث في السجلات`, supporting search by full or partial customer phone number.
- Applied RTL alignment and Arial Bold 14 styling to the new service-register windows and text fields.
- After intake confirmation, the generated contract is displayed in a preview window and a WhatsApp chat is opened with the customer's international Jordan number and a prepared message.
- After handover confirmation, the handover contract is displayed and a WhatsApp chat is opened with a prepared message.
- WhatsApp file attachment still requires the user to attach the displayed PNG and press Send; the application cannot silently upload or send files through WhatsApp without user confirmation.

## Latest service-register layout refinement

- Removed the separate `ملاحظات متعددة` field from the intake window.
- Renamed the remaining notes area to `اكتب الصيانة المطلوبة والملاحظات` and placed it directly below the device checklist.
- Moved the device checklist directly below `الملحقات المستلمة`.
- Added `الاطلاع على عقد الصيانة` to phone-search results. It opens the selected intake contract, or the handover contract when one exists, without opening WhatsApp.

## Latest edit-dialog layout refinement

- The manager edit dialog now uses a wider 1040x820 RTL layout with a minimum size to avoid clipped controls.
- Added explicit labels for `تسعيرة الصيانة للعميل` and `تكلفة قطعة الصيانة`.
- Placed `قائمة الفحص` beside the notes panel and loaded the saved checklist values for editing.
- The notes area is labeled `اكتب الصيانة المطلوبة والملاحظات` and uses right alignment and word wrapping.
- The intake confirmation action is now in a fixed footer and remains visible while the form scrolls.

## Final intake layout correction

- The intake form now has one large notes area on the left beside the checklist, matching the requested visual arrangement.
- The duplicate notes area below the checklist was removed.
- The confirmation button is placed immediately after the inspection section inside the scrollable form.
- The notes Text widget forces right alignment, word wrapping, and RTL typing behavior.

## Retail login interface redesign

- Replaced the plain centered login card with an asymmetric retail composition tailored to phone accessories, PlayStation and gaming, computer/network equipment, and surveillance systems.
- Preserved the existing authentication and password verification flow; the redesign is visual and does not change account or accounting behavior.
- Reused the packaged brand logo and navigation icons so the login screen works in the Windows EXE without external downloads.
- Added RTL-safe labels, right-aligned credential fields, a clearer login action, and an Enter-key shortcut for password submission.

## Web-inspired login refinement

- The login screen now uses a deep indigo web-style canvas with subtle geometric accents, coral/cyan highlights, and a more energetic retail presentation.
- The brand panel keeps the four store categories visible as interactive-looking visual tiles while preserving the existing authentication flow.
- The credential card uses a brighter surface, stronger hierarchy, clearer CTA contrast, and RTL-safe entry fields.
- No database, accounting, inventory, service-register, or permission behavior was changed by this visual revision.

## Supplied-image login background redesign

- Added the supplied technology/UI image as `login_background.png` and use it as a responsive full-window login background.
- Added a dark foreground treatment and opaque login panels so Arabic labels remain readable over the detailed artwork.
- Changed the login palette to charcoal, warm cream, amber, coral, and cyan accents for a professional visual direction distinct from the previous indigo-only version.
- Updated both Windows build workflows to verify and bundle `login_background.png` inside the EXE.
- Authentication, password hashing, roles, database behavior, and all internal screens remain unchanged.

## Royal-crimson animated login redesign

- Reworked the login composition with a royal-crimson and charcoal direction, warm gold accents, cream credential card, and the supplied technology background.
- Added a compact animated status indicator to give the landing screen a living, web-inspired feel without delaying or interfering with login.
- Added technology brand-name badges for the store's service areas: Apple, Samsung, Xiaomi, HP, Dell, Lenovo, PlayStation, Hikvision, and Dahua. These are text badges, not official logo artwork.
- Kept the four service categories visible: phone accessories, PlayStation and gaming, computer/network equipment, and surveillance systems.
- Authentication, password hashing, roles, database behavior, accounting, inventory, and internal screens remain unchanged.

## Transparent foreground refinement

- The activity panel, category grid, and their internal containers now use CustomTkinter's native transparent-frame setting so the supplied technology background remains visible through the marked regions.
- The login card remains opaque with a warm cream surface to preserve contrast for Arabic labels and credential entry.
- The supplied background remains bundled in both Windows workflows, and authentication and all business logic remain unchanged.

## Verification

The source passed Python compilation. Isolated tests passed password hashing and legacy-compatible verification, legacy-database maintenance-cost backfill, idempotence of the repair, maintenance-cost ledger posting, maintenance revenue reversal, managed transfer commission reversal, and balanced journal-entry checks across the operation matrix.

## Build

GitHub Actions must build the Windows executable on `windows-latest`. After uploading this release to the repository, run the workflow manually and download the artifact from the completed action. Do not overwrite or delete the shop's existing database before testing the new executable; make a backup first.

## Remaining operational recommendation

Before production use, test the new executable against a copied database, confirm the first login, confirm the administrator password remains changed after restart, and verify a maintenance-cost update changes both the cost report and the active ledger consistently.
