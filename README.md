# Privacy Policy for PauseNBuy
**Last Updated:** May 27, 2026

This Privacy Policy describes how PauseNBuy ("we," "us," or "our") collects, uses, processes, and discloses your information when you use the PauseNBuy mobile application (the "App"). 

We operate under a strict data minimization philosophy. To ensure full compliance with Google Play Developer Program Policies, this document comprehensively outlines our present offline tracking mechanics as well as our frameworks for optional, upcoming cloud-based data synchronization systems.

---

### 1. Information We Access, Collect, and Process
By using PauseNBuy, you grant explicit runtime permissions to allow the App to access specific system event layers. We categorize the processed information into the following distinct scopes:

#### A. Personal & Financial Information (Purchase History)
* **Mechanic:** The App utilizes the Android `BIND_NOTIFICATION_LISTENER_SERVICE` to detect incoming push notification streams broadcast by commercial and transactional applications.
* **Scope:** The processing is strictly confined to parsing textual string data lines representing order transactions, merchant names, and purchase totals to automatically populate your spending ledger. 
* **Control:** This process is completely local to your device by default. If optional cloud backup features are enabled by the user in future versions, this transaction ledger data will be transmitted securely over encrypted channels to our isolated cloud database instances solely for cross-device synchronization.

#### B. App Interactions & Activity Tracking
* **Mechanic:** The App utilizes the `PACKAGE_USAGE_STATS` boundary permission.
* **Scope:** This tracks when a user-specified storefront application enters the device foreground. This data is processed instantaneously to trigger localized mindfulness prompts and the "Champion Mode" system overlay (`SYSTEM_ALERT_WINDOW`).
* **Handling:** Foreground usage intervals are processed entirely ephemerally or stored in localized logs; this tracking data is never monetized, aggregated, or shared with external third parties.

#### C. Inventory of Installed Packages
* **Mechanic:** The App queries launchable applications installed on the host operating system.
* **Scope:** This inventory compilation is required solely to present you with a customizable selection checklist within the dashboard settings menu so you can explicitly choose which commerce utilities to monitor.

---

### 2. User Data Control, Rights, and Deletion Protocols
You retain absolute sovereignty over the lifecycles of any metrics recorded by PauseNBuy:

* **In-App Immediate Purge:** You can instantly trigger a total database destruction command by navigating to the App’s Dashboard Settings and selecting the "Delete All Data & Reset App" button. This completely wipes all local configurations and history records.
* **System-Level Erasure:** Completely uninstalling the App or executing a "Clear Storage" function via the Android OS Application Settings interface executes an unrecoverable wipe of the app's local sandbox partition.
* **Data Deletion URL:** For compliance validation, user inquiries, or manual data erasure verification requests, users can interact with our dedicated portal at: https://docs.google.com/forms/d/e/1FAIpQLScFH7TW6vQW9BvF0gWfGC4PMm_XHYBopaRcfquuGCOuyBdwQw/viewform?usp=header

---

### 3. Behavioral Automation & Graceful Feature Degradation
PauseNBuy operates using a modular, tiered runtime model. No permission requested by the onboarding wizard is strictly mandatory to access the utility. If you choose to deny or revoke permissions (`PACKAGE_USAGE_STATS`, `SYSTEM_ALERT_WINDOW`, or `BIND_NOTIFICATION_LISTENER_SERVICE`), the application gracefully degrades functions, remaining fully operational as a manual personal budgeting expense ledger.

---

### 4. Children's Privacy Compliance
PauseNBuy is strictly engineered and marketed for individuals who are at least 18 years of age or older. We do not knowingly monitor, interact with, or collect personal identifiers from children under the age of 13. If we discover that a minor has bypassed target demographic parameters and initialized tracking data arrays, we will purge those logs from our files immediately.

---

### 5. Modifications to This Policy
We reserve the right to update this Privacy Policy to reflect evolving software feature implementations or modifications to international regulatory compliance mandates. We encourage users to periodically review this page to remain informed of our privacy protections.

### 6. Contact Information
For legal, technical, or operational privacy questions regarding this application framework, please submit a formal inquiry to our developer compliance gateway at: developer.pausenbuy@gmail.com
