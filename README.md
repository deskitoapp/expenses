<p align="center"><img src="assets/icon.png" width="112" alt="Deskito Expenses icon"></p>

<h1 align="center">Deskito Expenses</h1>

<p align="center"><strong>Expense reports that fill themselves in: receipts, mileage and trips, delivered as PDF and XLSX, offline.</strong><br>
<em>Relax, we've got this.</em></p>

<p align="center">
<a href="https://github.com/deskitoapp/expenses/releases/latest"><img alt="Latest Windows release" src="https://img.shields.io/github/v/release/deskitoapp/expenses?label=windows&color=F26B3A"></a>
<img alt="Android and Windows" src="https://img.shields.io/badge/platforms-Android%20%7C%20Windows-444">
<img alt="Works offline" src="https://img.shields.io/badge/works-offline-2e7d32">
<img alt="No account" src="https://img.shields.io/badge/account-not%20needed-2e7d32">
<img alt="Free for personal use" src="https://img.shields.io/badge/personal%20use-free-1565c0">
</p>

<p align="center">
<a href="#download"><b>Download</b></a> ·
<a href="#features">Features</a> ·
<a href="docs/guides/README.md">Guides</a> ·
<a href="docs/faq.md">FAQ</a> ·
<a href="docs/privacy-and-permissions.md">Privacy</a> ·
<a href="https://www.deskito.app/en/expenses">Website</a>
</p>

<p align="center"><img src="assets/windows.png" width="420" alt="Deskito Expenses running on Windows"></p>

Deskito Expenses collects receipts, mileage and trips while you work and, at month-end, produces a delivery PDF with every receipt plus an XLSX workbook with the totals already calculated. Records are kept in an encrypted database on your device. No account, no cloud, no subscription and no network permission.

## At a glance

| Topic | Details |
| :--- | :--- |
| **Platforms** | Android (Google Play) · Windows 10/11 x64 (installer or portable ZIP) |
| **Account** | Not needed. No sign-up, no ads, no tracking, no analytics. |
| **Network** | None. Network permissions are removed from the Android app, and the build fails if one is added. |
| **Your data** | On the device, in an AES-256 encrypted database (SQLCipher) with encrypted attachments. |
| **Languages** | English and Italian |
| **Price** | Free for personal, educational and non-commercial use |

## Who it's for

- Business travellers and sales representatives
- Field technicians reimbursed for mileage
- Freelancers who rebill expenses to clients
- Volunteers and association members submitting expense claims

## Download

| Platform | Get it |
| :--- | :--- |
| **Windows 10/11 (x64)** | [**Installer (.msi)**](https://github.com/deskitoapp/expenses/releases/latest/download/DeskitoExpenses-windows-x64.msi) — recommended. Installs for your user only, no administrator rights, Start menu entry. |
| | [Portable ZIP](https://github.com/deskitoapp/expenses/releases/latest/download/DeskitoExpenses-windows-x64-portable.zip) — unzip anywhere and run `Deskito Expenses.exe`. |
| **winget** | `winget install Deskito.Expenses` — available once the package is approved in the winget catalog. |
| **Android** | [Get it on Google Play](https://play.google.com/store/apps/details?id=com.DataChasky.DeskitoExpenses) |

All versions, release notes and `SHA256SUMS`: [Releases](https://github.com/deskitoapp/expenses/releases). **Updating:** run the new installer over the old one, or replace the portable folder; your data lives in your user profile and is kept. **First launch:** the Windows build is not code-signed yet, so Windows may show an "unknown publisher" warning; compare the file's SHA-256 with `SHA256SUMS` on the release page.

<p align="center">
<img src="assets/01-home.png" width="190" alt="Deskito Expenses on Android: home">
<img src="assets/02-expense.png" width="190" alt="Deskito Expenses on Android: expense">
<img src="assets/03-deliver.png" width="190" alt="Deskito Expenses on Android: deliver">
<img src="assets/04-mileage.png" width="190" alt="Deskito Expenses on Android: mileage">
</p>

<a id="features"></a>

## Features

### Every expense in seconds

- Photograph a receipt, or share a photo or PDF from any app.
- One-tap dates, icon categories and payment method.
- Electronic invoices (XML or P7M): amount, VAT, supplier and invoice number are read without retyping.
- Receipt and card slip for the same purchase? The app suggests merging them so nothing is counted twice.
- Several line items from one document, such as room and dinner on the same hotel bill.

### Mileage and trips

- Mileage at your own rate per km, with saved routes, one-way or return in one tap.
- Suggested trips that group expenses by place and date.
- Foreign currencies with exchange rate, personal share, company-paid items, and expenses without receipt with a written reason.

### Delivery in one tap

- Delivery PDF: cover with totals, itemised list, missing-receipt declaration and every receipt on its own page.
- XLSX workbook with real formulas: summary, category totals and a filterable table.
- Also CSV, JSON and a ZIP archive with all original files.

### Only the fields you use

- Choose a profile (Just me, Freelancer, Employee): cost centres, clients and rebilling, VAT and meal attendees appear only when needed.

## How your data moves

```mermaid
flowchart LR
  you(["You"]) --> app["Deskito Expenses<br/>on your phone or PC"]
  app --> files[("Files on your device<br/>PDF · exports · backups")]
  app -.-x|"no network permission"| net(("Internet"))
```

The Android app declares no permissions at all: no network, no camera permission (photos go through the system camera app, files through the system picker).

## Technical details

| Item | Specification |
| :--- | :--- |
| **Imports** | Photos, PDF, electronic invoices (XML, P7M) |
| **Export** | PDF, XLSX with formulas, CSV, JSON, ZIP of originals |
| **Storage** | SQLCipher AES-256 database, encrypted files |
| **Profiles** | Just me, Freelancer, Employee |

## On Windows

- Add receipts by dragging photos, PDFs or electronic invoices onto the app.
- Records and attachments are encrypted on the PC with keys protected by Windows.
- Data folder: `%APPDATA%\Deskito Expenses`. Back it up to keep your work; it is not removed when you update or uninstall.

## Guides

- [How to build a PDF and XLSX expense report from receipts offline with no cloud](docs/guides/en/build-pdf-xlsx-expense-report-from-receipts-offline.md)
- [How to import XML and P7M electronic invoices into your expense report accurately](docs/guides/en/import-xml-p7m-electronic-invoices-into-expense-report.md)
- [How to track mileage reimbursement and grouped business trips offline](docs/guides/en/track-mileage-reimbursement-grouped-business-trips-offline.md)

More languages: [docs/guides](docs/guides/README.md)

## Frequently asked questions

<details><summary><b>Does Deskito Expenses upload receipts?</b></summary>

No. The Android app has no network permission and no account; records and attachments stay in an encrypted vault on the device.

</details>

<details><summary><b>What do I hand in to accounting?</b></summary>

A delivery PDF (cover with totals, itemised list, every receipt on its own page) and an XLSX workbook with live formulas. CSV, JSON and a ZIP of the originals are also available.

</details>

<details><summary><b>Can it read electronic invoices?</b></summary>

Yes. XML and P7M electronic invoices are imported with amount, VAT, supplier and invoice number, without retyping.

</details>

<details><summary><b>How does mileage work?</b></summary>

Set your rate per km, save frequent routes and add a trip one-way or return with one tap.

</details>

<details><summary><b>Can I handle foreign currencies?</b></summary>

Yes, with the exchange rate you enter, plus personal share and company-paid items.

</details>

All 15 answers: [docs/faq.md](docs/faq.md)

## Good to know

- Tax and reimbursement rules depend on your country and company policy. The app helps collect and organise data; check doubtful cases with your accountant.

**This page in other languages:** [de-DE](docs/i18n/README.de-DE.md) · [es-ES](docs/i18n/README.es-ES.md) · [fr-FR](docs/i18n/README.fr-FR.md) · [id](docs/i18n/README.id.md) · [it-IT](docs/i18n/README.it-IT.md) · [nl-NL](docs/i18n/README.nl-NL.md) · [pl-PL](docs/i18n/README.pl-PL.md) · [pt-BR](docs/i18n/README.pt-BR.md) · [tr-TR](docs/i18n/README.tr-TR.md)

## License and support

- Free for personal, educational and non-commercial use. Business use requires a commercial license: see [LICENSE.md](LICENSE.md), the [terms](https://www.deskito.app/en/terms) or write to [licenze@deskito.app](mailto:licenze@deskito.app).
- Privacy policy: [www.deskito.app/en/privacy](https://www.deskito.app/en/privacy) · details for this app: [privacy and permissions](docs/privacy-and-permissions.md).
- Questions and feedback: [deskitoapp@gmail.com](mailto:deskitoapp@gmail.com).
- Source code is not public. This repository hosts the Windows releases, documentation and changelog.

## More Deskito apps

| App | What it does |
| :--- | :--- |
| [Deskito Factory](https://github.com/deskitoapp/factory) | Read machine and PLC tags from your phone — no heavy vendor suites. |
| [Deskito Flow](https://github.com/deskitoapp/flow) | Plan a real project with Gantt and deadlines without a steep course. |
| [Deskito Notes](https://github.com/deskitoapp/notes) | Do the inspection and hand over the PDF report before leaving. |
| [Deskito Print](https://github.com/deskitoapp/print) | Print labels, barcodes and packing forms right from the warehouse. |
| [Deskito Diff](https://github.com/deskitoapp/diff) | Return to the exact spot and see what changed between two photos. |
| [Deskito Space](https://github.com/deskitoapp/space) | Walk through a room and get a 2D floor plan and a 360° tour in one file. |
| [Deskito Measure](https://github.com/deskitoapp/measure) | Count and measure parts in seconds from a single photo. |
| [Deskito Send](https://github.com/deskitoapp/send) | Move files and notes between phone and PC — no cables, no cloud. |
| [Deskito Pulse](https://github.com/deskitoapp/pulse) | Hear if a machine is unhealthy with your phone — before it breaks. |
| [Deskito Meeting](https://github.com/deskitoapp/meeting) | Real-time meeting minutes, offline and without recording. Nothing leaves the device. |
| [Deskito MQTT](https://github.com/deskitoapp/mqtt) | Local MQTT broker, live topic inspector, bridge and IoT dashboards offline. |
| [Deskito Net](https://github.com/deskitoapp/net) | Your network explained on a live map: devices, open ports and checks offline. |

<p align="center"><sub>Deskito Expenses is part of <a href="https://www.deskito.app/en">Deskito</a>: simple apps for field and office work that run on your device, with no account and no cloud.</sub></p>
