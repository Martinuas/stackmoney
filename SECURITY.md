# Security

## Reporting a problem

If you find a security issue, please report it privately. Don't open a public issue.

- On GitHub, go to the **Security** tab of this repository and choose **Report a vulnerability**.
- Include what you found, the steps to reproduce it, and which browser and device you used.

I'll reply as soon as I can and credit you in the fix unless you'd rather stay anonymous.

## How the app protects your data

- **Nothing leaves your device.** There's no server, account, analytics or ads. A Content Security Policy in `index.html` makes the browser block every connection to other sites, so the app can't send data anywhere even by mistake.
- **No third-party code.** There are no outside scripts, fonts or images. Everything is in `index.html`.
- **Restored backups are checked.** Text from a backup is always shown as plain text, never run as code. Internal IDs are checked on load, and any unsafe ID is replaced. That keeps a tampered backup file from running code.

## Limits to know about

- **Data isn't encrypted.** It's stored in the browser's own storage (`localStorage` and IndexedDB). Anyone who can open your browser profile on your device can see it. Don't use a shared or public computer.
- **Backups are plain text.** Keep backup files somewhere only you can open.
- **The app never needs sensitive data.** Don't enter account numbers or passwords. Balances and amounts are all it uses.

## Supported version

Only the latest version at [moneymartin.com](https://moneymartin.com) gets fixes. The version number is shown on the About page.
