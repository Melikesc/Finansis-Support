# Privacy Policy – Finansis

Last updated: 2026-12-3

**Finansis** ("App") helps you track personal finances without creating an account or signing in. Your financial records stay on your device by default.

### **Information Processed and Local Storage**

Finansis processes only the data you enter or import:

* **Financial Records:** Credit card payment details (cardholder name, bank, last 4 digits, dates, amounts, and statement history), house payments (rent, bills, schedules, and edit history), portfolio balances and transactions (`TRY`, `USD`, `EUR`, `GBP`), monthly spending limits, and statement spending summaries.
* **Preferences:** Language, appearance, reminder schedules, optional app lock, and AI consent choices.

This data is stored locally on your device to manage your payments, schedules, and local reminder notifications. If you turn on app lock, Face ID, Touch ID, or device passcode checks are handled by iOS; Finansis never accesses your biometric data.

Finansis does not collect location data, show ads, or use third-party analytics or tracking SDKs, and does not sell your data.

### **Optional Smart PDF Analysis (Third-Party AI)**

Smart PDF Analysis is **off by default** and runs only with your **explicit permission**.

* When enabled, the entire selected statement or invoice PDF—which may include personal and financial information—is sent via **Firebase Cloud Functions** to **Google Gemini** to extract payment details and, where needed, categorize spending.
* Where supported, spending categorization runs on your device using local processing and rules without sending spending data externally.
* If you decline permission, no PDF leaves your device and you can add entries manually.

### **Third-Party Services**

Finansis communicates with external services only for optional PDF analysis and exchange rates:

* **Google Gemini** (optional PDF analysis with your consent): [Gemini API Additional Terms](https://ai.google.dev/gemini-api/terms) · [Google Privacy Policy](https://policies.google.com/privacy)
* **Firebase Cloud Functions** (relays authorized PDF data to Gemini): [Firebase Privacy & Security](https://firebase.google.com/support/privacy) · [Firebase Data Processing Terms](https://firebase.google.com/terms/data-processing-terms)
* **Frankfurter** (retrieves reference exchange rates for `TRY`, `USD`, `EUR`, and `GBP` via standard network requests without sending your financial records): [Frankfurter](https://frankfurter.dev/)

Once PDF data is transmitted with your consent, external processing and retention are governed by the respective providers' terms and policies.

### **Your Controls, Retention, and Deletion**

* **Withdraw AI Consent:** Turn off **Settings → AI & Privacy → Smart PDF Analysis** anytime to stop future external PDF sharing.
* **Export & Delete Data:** Export records via **Settings → Export Data (CSV)**, or delete active in-app data via **Settings → Delete All Data** (or by uninstalling the App).

Deleting in-app data removes active records inside Finansis on your device, but does not automatically erase device/cloud backups, previously exported CSV files saved elsewhere, or PDF data already sent to Google Gemini/Firebase with your permission.

### **Age and Contact**

Finansis is not directed to children under 13. Use of the Smart PDF Analysis feature is subject to the applicable terms of use and age requirements of the relevant third-party services.

Updates to this policy are published inside the App. Questions or privacy requests: `finansisapp@gmail.com`.

Effective date: December 11, 2026
