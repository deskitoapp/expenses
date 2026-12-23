# Deskito Expenses: privacy and permissions

Deskito apps work on your device. There is no Deskito account, no advertising, no tracking and no analytics, and no usage data is collected. This page lists exactly what the app can access and why.

## Network

The Android app declares no permissions at all: no network, no camera permission (photos go through the system camera app, files through the system picker).

```mermaid
flowchart LR
  you(["You"]) --> app["Deskito Expenses<br/>on your phone or PC"]
  app --> files[("Files on your device<br/>PDF · exports · backups")]
  app -.-x|"no network permission"| net(("Internet"))
```

## Android permissions

None. The app's manifest declares no permissions.

You can check them on your phone in **Settings → Apps → Deskito Expenses → Permissions**, or in the "About this app" section of the Google Play listing.

## Where your data is stored

- **Android:** in the app's private storage, readable only by the app.
- **Windows:** `%APPDATA%\Deskito Expenses`. The program itself is installed separately, so updating or uninstalling keeps your data. Delete this folder to reset the app.
- **Stored as:** On the device, in an AES-256 encrypted database (SQLCipher) with encrypted attachments.

## What is never collected

- No account, e-mail or phone number.
- No analytics, crash reporting or advertising identifiers.
- No contacts, location or call logs.

Full policy: [www.deskito.app/en/privacy](https://www.deskito.app/en/privacy). Questions: [deskitoapp@gmail.com](mailto:deskitoapp@gmail.com).
