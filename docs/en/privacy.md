# Privacy Policy

[🏠 Document Top](../index.md) | [⚖️ Terms of Service](./terms.md) | [🔒 Privacy Policy](./privacy.md)

---

> Read the current [Privacy Policy](https://vsa.pictures/help/en/privacy.html) on the official VSA Help site.

Last updated: December 2, 2026

## 1. Introduction

This Privacy Policy explains how the Operator of Virtual Snap Archive (creator name: FefaEther, the "Operator") handles personal and user data in the photo management application "Virtual Snap Archive" ("VSA" or the "App") and the related website (`https://vsa.pictures`).

VSA is designed around managing data on your own PC. Photos, thumbnails, metadata, and settings are primarily stored locally. Certain features—such as VSA account authentication, cloud storage, public albums, X posting, BOOTH Plus entitlement claims, and update checks—communicate with external services when you use them.

## 2. Data Stored Locally

The App primarily stores the following data on your PC:

- Photos and thumbnails
- Photo metadata such as capture time, world name, users in the same instance, and camera information
- App settings such as import folders, export destinations, display settings, and compression settings
- User-created settings such as X posting presets

Because users can choose any watched folder and export destination, VSA requests broad local file access. VSA does not collect or transmit unrelated files on your PC without a user-selected feature or setting.

## 3. Data Collected and Sent Externally

The following features collect, send, or store data via the VSA website API or external services when used.

### 3.1 VSA Account and Authentication

For registration, sign-in, email verification codes, passkey authentication, OAuth login, and desktop app linking, data such as email address, authentication state, session data, display name, avatar image, device information, and OAuth login details are sent to and stored on VSA servers (Cloudflare D1). The desktop app stores authentication credentials in a protected area on your device.

### 3.2 Cloud Storage

When cloud storage is enabled, selected photo files, file names, file sizes, MIME types, capture time, dimensions, and metadata are sent to the VSA website API and stored in Cloudflare R2 and Cloudflare D1. Cloud storage is optional; availability, plans, and quotas vary.

### 3.3 Share Links and Public Albums

When public albums or shared event albums are used, shared photos, album metadata, link identifiers, and access settings are sent to and stored by the VSA website API.

### 3.4 X Posting

When X posting is used, post text, selected images, X account linking status, monthly usage points, and plan information are sent to the VSA website API. VSA shows your monthly limit and post content before posting, and posts to X only after you explicitly confirm each post. Linking your X account only prepares the posting feature; linking alone never posts automatically.

### 3.5 BOOTH "Early Supporter Edition (¥600)" Plus Entitlement Claims

When a purchaser of the BOOTH "Early Supporter Edition (¥600)" submits a claim for the included 30-day VSA Plus entitlement, we collect and process:

- Purchaser name, target VSA account email address, BOOTH order number, and optional notes submitted through the claim form
- Claim ID messages sent from the purchasing BOOTH account to our shop and the verification record matched against BOOTH order history (product, variation, and payment completion)

This information is used solely to verify eligible purchases, issue the 30-day Plus entitlement, prevent duplicate or fraudulent claims, and respond to support inquiries.

### 3.6 Cookies, Local Storage, Abuse Prevention, Analytics, and External APIs

- **Cookies and Local Storage**: The website uses cookies and browser local storage to maintain sign-in sessions, theme preferences, and analytics consent settings.
- **Cloudflare Turnstile**: Used on registration, login, and verification screens to prevent abuse. Cloudflare may process IP address, User-Agent, and browser/network environment information.
- **Google Analytics 4 (GA4)**: Loaded on the website only after you opt in via analytics settings. When enabled, page URLs, referrers, device/browser info, and screen interaction events are sent to Google.
- **Contact Form (Google Forms)**: When you use the embedded contact form, submitted details and connection data are transmitted to Google.
- **Transactional Email**: Cloudflare Email or equivalent mail delivery services are used to send verification codes, password resets, email-change notices, and invitation emails.
- **External APIs and Update Checks**: Server status features may query VRChat and Steam public status APIs. App update checks access GitHub Releases or related endpoints.

## 4. Purposes of Use

The Operator uses collected data for:

- Providing and maintaining the App and related website
- Running user-selected features such as photo management, cloud storage, public albums, and X posting
- Managing authentication, plans, monthly posting points, and entitlement periods
- Verifying BOOTH Early Supporter Edition (¥600) orders, issuing VSA Plus entitlements, and preventing duplicate or fraudulent claims
- Preventing abuse, spam, and excessive load
- Investigating incidents, improving security and quality, and providing user support

## 5. External Services and External Data Transmission Notice

VSA may transmit or store data with the following external services to provide features, prevent abuse, and improve the service. Because these providers operate globally, data may be stored or processed on servers outside Japan (including the United States). Each provider's own privacy policy and terms also apply.

| Recipient / Service | Primary Data Transmitted or Processed | Purpose |
| --- | --- | --- |
| Cloudflare (Workers / D1 / R2 / Email) | Account data, uploaded photos and metadata, BOOTH claim/verification records, transactional emails | Website/API hosting, authentication, storage, email delivery |
| Cloudflare Turnstile | IP address, User-Agent, browser and network environment information | Bot and abuse prevention |
| Google (Google Analytics 4, opt-in only) | Page URLs, referrers, device/browser info, screen interaction events | Website analytics and improvement |
| Google (Google Forms / OAuth) | Contact form entries, OAuth credentials, connection data | Support inquiries and Google sign-in |
| X (X Corp.) | OAuth linking info, user-selected post text and images | X account linking and user-confirmed posting |
| GitHub | Update check requests (IP address, User-Agent, etc.) | Checking latest releases and installer downloads |
| VRChat / Steam (Public status APIs) | Status check requests | Displaying service status |

## 6. Data Retention, Deletion, and Disclosure Requests

Local data can be deleted by removing the App's storage folders, database, and settings files on your PC.

To delete cloud photos, account data, share links, or X linking data, use the account deletion feature in web account settings or contact the Operator below. Even after account deletion, residual copies may remain temporarily in system logs or backups before being automatically purged.

For **BOOTH entitlement claim and verification records**, to prevent duplicate issuance and maintain transaction audit integrity, the link to your user account is cleared upon account deletion, while necessary claim details (such as order number, purchaser name, and verification records) may be retained for the required period.

To request notification of purposes of use, disclosure, correction, addition, deletion, or suspension of use of retained personal data—or to request disclosure of the Operator's legal name and address under applicable Japanese law—please email the contact address below. After verifying your identity, we will respond without delay in accordance with law.

## 7. Security and Incident Response

The Operator applies reasonable safeguards, including encrypted transport, protected on-device storage, and access controls. In the event of a personal data breach, loss, or unauthorized disclosure, the Operator will investigate the cause, take steps to prevent further harm, and report to authorities and notify affected individuals as required by law. However, no internet transmission or digital storage is completely secure.

## 8. Minors

You may not use the App or related website if you are under 13 years old. If you are at least 13 but under 18, use VSA only with parental or guardian consent.

## 9. Changes

This Policy may be updated due to feature additions, third-party service changes, or legal requirements. Significant changes will be announced with the revised content, effective date, and notice method on the website, in the App, or in release notes.

## 10. Contact

For privacy inquiries or data requests, contact:

virtualsnaparchive@gmail.com
