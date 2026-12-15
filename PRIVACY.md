# Privacy Policy — FinSheet Clean

_Last updated: 2026-12-15_

FinSheet Clean is a Chrome extension that extracts tables from the web page you are viewing and turns messy
financial text into clean numbers for Excel and Google Sheets.

## What stays on your computer
- **All table data is processed locally in your browser.** Table contents are read from the page, cleaned,
  previewed, and exported (.xlsx, .csv, or clipboard) on your device. They are never sent to us or to any
  third party.
- **We collect no browsing history, page content, or financial data.** The extension only reads a page when you
  click its toolbar icon (Chrome's `activeTab` permission), and only to find tables on that page.
- **We run no servers and use no analytics, ads, or trackers.**

## What is stored
Stored on your device with `chrome.storage.local` only:
- your toggle settings (units, negatives, leading zeros, scale);
- your free-export counter for today (a number and a date);
- if you buy Pro: your license key, its activation ID, and the time of the last license check.

## The only network request
If you choose to activate Pro, the extension sends your **license key** and the name "FinSheet Clean Chrome"
to LemonSqueezy's license API (`api.lemonsqueezy.com`) to activate, check (about once a day), or deactivate it.
No table data, URLs, or personal details are included. LemonSqueezy handles payments and license records under its
own privacy policy: https://www.lemonsqueezy.com/privacy. Free users make no network requests.

## Optional permission
Some sites show their tables inside embedded frames from another domain. In that case the extension can ask
(only when you click the button) for permission to read that specific site. You may decline; you can remove it
at any time in `chrome://extensions`.

## Permissions used
- `activeTab`, `scripting` — read tables on the page you opened the extension on.
- `storage` — save settings and the license/usage state above.
- `clipboardWrite` — the "Copy for Google Sheets" button.

## Contact
Questions: add your support email or website here before publishing.
