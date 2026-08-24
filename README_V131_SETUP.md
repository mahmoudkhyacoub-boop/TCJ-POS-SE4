# Trend Center Jordan V131 — Complete Package

## Contents

This release contains the audited Python source, Windows build workflow, navigation icons, application icons, requirements, release notes, and audit checklist.

The GitHub Actions workflow is located at `.github/workflows/build.yml`. The root-level `build.yml` is also included for compatibility with the previous folder layout.

## Safe installation procedure

1. Make a complete backup of the live SQLite database and invoice files before replacing any program files.
2. Create a new GitHub repository or use a clean branch and upload the complete folder contents, including hidden folders such as `.github`.
3. Confirm that `main.py`, `requirements.txt`, `icon.ico`, `icon.png`, and `nav_icons/` are present in the repository root.
4. Run the GitHub Actions workflow manually or push to the `main` branch.
5. Download the generated Windows artifact named `Trend_Center_Jordan_V131_EXE`.
6. Test the EXE first against a copy of the shop database, not the live database.
7. Verify sales, purchases, maintenance, transfers, bank/CLIQ movements, deletion/edit reversal, reconciliation, and financial-position snapshots before using it operationally.

## Independent device-service register

The package adds a separate button named `سجل استلام وتسليم الأجهزة` in the employee and manager dashboards. It does not use the old `قسم الصيانة` button or its handlers. The register uses separate operational tables in the same SQLite database, supports intake/handover records and device-specific checklists, and stores PNG contracts beside the database.

Technician names are standalone records managed by the manager only. Employees cannot choose, add, or change technicians and cannot see service price, part cost, or profit fields. Managers can assign technicians, edit the operational financial fields, and filter the informational inquiry by date and technician.

The displayed service price, part cost, theoretical profit, technician share, and shop share are operational information only. They do not create accounting journal entries, cash movements, inventory movements, debts, or updates to the existing financial reports.

## Transparent supplied-image login interface

The supplied technology image remains visible through the activity panel and category tiles using CustomTkinter's native transparent-frame behavior. The credential card intentionally stays opaque so the username, password, and login action remain readable. The background file is `login_background.png` and is bundled by both Windows workflows.

## Supplied-image login interface

The login screen uses the supplied technology/UI artwork as a responsive full-window background. The foreground uses charcoal, warm cream, amber, coral, and cyan accents with an opaque RTL login card for readability. Ensure `login_background.png` is present beside `main.py`; both GitHub Actions workflows now verify and bundle it into the Windows executable.

## Retail login interface

The main login screen now uses a retail-oriented layout for Trend Center Jordan. It presents the store brand alongside visual category cues for phone accessories, PlayStation and gaming, computer/network equipment, and surveillance systems. The authentication flow remains unchanged, and the username and password fields accept Arabic/RTL-aligned entry.

## Corrected edit-layout build

The corrected manager edit dialog and intake footer are built by the GitHub Actions workflow as `Trend_Center_Jordan_V131_Service_Register_EditLayout.exe`. Use this new artifact name and do not launch an older `Trend_Center_Jordan_V131_Service_Register.exe` file from a previous build.

## Search and WhatsApp behavior

The intake form now has one notes area labeled `اكتب الصيانة المطلوبة والملاحظات`; the separate multiple-notes area was removed. The checklist appears directly below `الملحقات المستلمة`, followed by the notes area.

The phone-search window includes `الاطلاع على عقد الصيانة`. Select a record and use this button to preview its intake contract, or its handover contract when available, without opening WhatsApp.


The independent register button now contains `البحث في السجلات` instead of a refresh button. Search accepts a full or partial customer phone number. All new windows and text areas use right-to-left alignment with Arial Bold 14.

After intake or handover confirmation, the PNG contract opens in a preview window and the application launches a WhatsApp chat for the normalized Jordanian phone number with a prepared message. The user must attach the displayed PNG and press Send; Windows and WhatsApp do not permit silent file sending from this local application.

## BANK and CLIQ policy

BANK and CLIQ are one financial asset. New CLIQ operations are posted to `BANK`; historical `CLIQ` journal rows remain readable and are included in bank movements for compatibility. CLIQ remains visible as a payment-channel detail, but it is not added as a second asset in liquidity totals.

## Important limitation

This source package does not contain a Windows EXE unless an EXE is explicitly present in the archive. The included GitHub Actions workflow builds the Windows EXE on `windows-latest` and uploads it as an artifact.
