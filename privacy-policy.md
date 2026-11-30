# Privacy Policy – Finansis

Last updated: 2026-11-30

This Privacy Policy explains how your information is handled when you use the Finansis mobile application ("Application").

### **Data Stored Locally on Your Device**

The Application does not require an account or sign-in. By default, financial data you enter or import stays locally on your own device:

* Credit card records (cardholder name, bank name, last 4 digits, statement and due dates, payment amounts)
* House payments and recurring payment schedules
* Portfolio holdings, transactions, and monthly spending limit
* Card statement spending breakdowns (stored on your device with file protection)
* Notification, language, appearance, and app lock preferences

Face ID, Touch ID, and passcode authentication for the app lock are handled entirely on your device by iOS; biometric data is never accessed or transmitted externally. Payment reminders are scheduled strictly as local notifications on your device.

The Application does not collect location data, provide location-based recommendations, send marketing or promotional messages, or collect usage analytics or crash reporting data (Analytics / Crashlytics).

### **Smart PDF Analysis and Sharing with Google Gemini**

When you import a credit card statement or invoice PDF (inside the app or through the Share Extension) and choose automatic extraction, the **Smart PDF Analysis** feature is used.

This feature works only with your **explicit permission**. When you grant permission, your entire selected PDF file (which may contain personal and financial information such as cardholder name, bank or provider details, last 4 digits, amounts, dates, and transaction or invoice lines) is transmitted through **Firebase Cloud Functions** to **Google Gemini** to extract payment details and, when needed, categorize your spending.

If you do not grant permission, your PDF files do not leave your device and you can continue adding your entries manually.

### **On-Device Analysis**

On supported devices, spending categorization with Apple Intelligence and rule-based categorization run entirely on your device without sending your spending data externally.

### **Exchange Rates**

A third-party exchange rate service is used to retrieve current exchange rates. Your personal or financial records are not shared in these requests.

### **Third-Party Services**

Within the scope described above, the Application communicates only with the following third-party services:

* [Google Privacy Policy (Google Gemini)](https://policies.google.com/privacy) — For processing PDF files shared solely with your explicit permission
* [Firebase Privacy and Security (Firebase Cloud Functions)](https://firebase.google.com/support/privacy) — For relaying PDF data shared with your explicit permission to Google Gemini
* Exchange Rate Service — For retrieving daily exchange rates (no personal or financial records are shared)

Each third-party provider is governed by its own privacy policy and data handling terms.

### **Revoking Permission and Deleting Your Data**

* **Revoking Permission:** You can revoke Smart PDF Analysis permission at any time by turning off **Settings → AI & Privacy → Smart PDF Analysis**. Once disabled, no PDF data is sent to Google Gemini.
* **Exporting Data:** You can export your local records as a file on your device via **Settings → Export Data (CSV)**.
* **Deleting All Data:** You can permanently delete all locally stored cards, house payments, portfolio records, spending breakdowns, pending shared PDF files, and your AI permission at any time via **Settings → Delete All Data**. Uninstalling the Application also removes all local data.

### **Children's Privacy**

The Application is not directed to children under the age of 13 and does not knowingly collect personal information from children.

### **Changes and Contact**

Updates to this Privacy Policy will be published within the Application. If you have questions about privacy, please contact us at `finansisapp@gmail.com`.

Effective date: November 30, 2026
