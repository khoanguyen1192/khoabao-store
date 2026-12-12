# Privacy Policy for QR Inventory - Barcode Scanner

**Effective Date:** August 19, 2026<br>
**Last Updated:** December 12, 2026<br>
**Developer:** Khoa Bảo Store (Legal Owner: NGUYEN DINH BAO KHOA)

---

## 1. Introduction

This Privacy Policy explains how the iOS application **QR Inventory - Barcode Scanner** (displayed on the Home Screen as **QR Inventory**, and previously as **QR Scanner**) (the “App”) handles information when you scan or create codes, organize a code library, manage inventory projects, use product lookup, optionally create and manage Dynamic QR links and Insights, or purchase a subscription.

The App is developed and maintained by **Khoa Bảo Store** (“we,” “us,” or “our”). By using the App, you acknowledge the practices described in this Privacy Policy. If you do not agree with this policy, please do not use the App.

The App does not require you to create an account.

---

## 2. Privacy Summary

- Ordinary static scanned/generated codes, saved history, projects, inventory records, imported CSV data, and preferences are stored locally on your device. If you explicitly create a Dynamic QR link in a version that supports it, its title and destination are stored online as described in Section 5.6.
- Camera frames and images selected for code or text recognition are processed on your device and are not uploaded by us.
- When you request product information for a numeric barcode, the barcode is sent to the Open Food Facts API.
- Firebase may process app configuration, installation, technical, and app-usage information when those services are enabled.
- RevenueCat and Apple process subscription and purchase information needed to provide and restore premium access.
- In versions supporting AI QR artwork, you can optionally send an art description and a chosen style to our backend and its image-generation providers. The genuine QR is composed and checked locally. See Section 5.7.
- We do not sell your personal data.
- We do not use your scanned content, inventory records, contacts, calendar data, or photos for advertising.
- The App does not currently request the Identifier for Advertisers (IDFA) or track you across apps and websites owned by other companies.

---

## 3. Information You Create and Store Locally

### 3.1 Code and Inventory Data

Depending on the features you use, the App may store the following data locally on your device:

- QR code and barcode values that you scan, enter, or create
- Names, labels, formats, favorites, and scan dates
- Information you choose to encode in a QR code, such as text, website URLs, Wi-Fi details, contact details, calendar details, phone numbers, email content, or locations
- Project names, project settings, inventory items, quantities, prices, shelves, SKUs, tags, notes, minimum stock levels, expiration dates, and transaction history
- CSV catalogs you import and reports you generate
- App preferences, onboarding status, theme and language choices, free-scan counters, and cached subscription status

This content remains on your device unless you intentionally share or export it, request an online product lookup, explicitly create or manage a Dynamic QR link as described in Section 5.6, optionally request AI artwork as described in Section 5.7, or use an operating-system action that sends the content to another app or service.

### 3.2 CSV Import and Export

CSV files selected for import are read by the App to create or update local inventory records. Exported CSV files are created locally in temporary app storage. They leave the App only when you choose a destination through the iOS share sheet or another system action.

Files that you export to another app, cloud provider, email service, or storage location are governed by that recipient’s privacy practices.

### 3.3 Clipboard

The App can copy code content or a Wi-Fi password to the system clipboard only when you select a copy action. Other apps may be able to read clipboard content according to your device settings and Apple’s platform behavior.

---

## 4. Device Permissions

The App requests permissions only when needed for a feature you choose.

### 4.1 Camera

Camera access is used to scan QR codes and barcodes and to perform visual text recognition. Camera frames are processed on the device and are not uploaded by us.

### 4.2 Photos

The App accesses only images you select for scanning or visual recognition. Add-only Photo Library permission may be requested when you choose to save a generated code image. Selected images and recognized text are processed on the device and are not uploaded by us.

### 4.3 Contacts

When you scan a supported contact code and explicitly choose **Add Contact**, the App requests Contacts permission to save that contact on your device. The App does not upload your address book or use your contacts for analytics or advertising.

### 4.4 Calendar

When you scan a supported calendar code and explicitly choose **Add to Calendar**, the App requests Calendar permission to save that event on your device. The App does not upload your calendar database or use calendar content for analytics or advertising.

### 4.5 Location Content

The App can scan, create, and locally save QR codes containing coordinates or place information that you provide. The App does not request access to iOS Location Services to determine your device’s precise GPS location.

You can manage permissions at any time in **iOS Settings → Privacy & Security**.

---

## 5. Information Processed by Online Services

### 5.1 Firebase Remote Config and Analytics

The App integrates Firebase services provided by Google LLC.

**Firebase Remote Config** is used to deliver operational configuration such as feature availability, free-scan limits, paywall behavior, and update settings. Firebase documents that Remote Config may process information such as country code, language, time zone, operating-system version, app version, bundle identifier, Firebase app identifier, and a Firebase installation identifier.

When **Firebase Analytics** collection is enabled in the production configuration, it may process:

- App interactions and feature events
- Screen names and onboarding progress
- Paywall and purchase-flow events
- Subscription transaction events and status
- App version and general device or operating-system information
- Installation or vendor identifiers made available to Firebase under the final SDK configuration

We use this information to operate the App, understand aggregate feature usage, improve reliability and usability, measure purchase-flow performance, and configure features. We do not intentionally include scanned code payloads, selected photos, contact or calendar content, imported CSV content, or inventory record details in Firebase analytics events.

**Optional ad measurement in version 1.1.7.** Ad measurement is off by default and can be enabled during onboarding or in the app’s privacy settings in version 1.1.7. Google’s on-device conversion measurement uses de-identified app event data to measure app installs. From 1.1.8 through 1.1.15, ad measurement is disabled. Firebase Analytics continues to measure app usage. We do not provide scanned content, email addresses, or phone numbers for advertising measurement.

**Optional measurement starting in version 1.1.16.** Both usage analytics and advertising campaign measurement start off. You may decline both, enable usage analytics alone, or enable both. Settings lets you withdraw either consent. Turning off usage analytics also turns off campaign measurement and clears local Firebase Analytics data. Ad personalization and ad user data remain disabled.

If Firebase Analytics collection is disabled in a release configuration, developer-defined analytics events are not sent to Firebase Analytics. Firebase Remote Config may still process the technical and installation information required to provide remote configuration.

Learn more:

- [Firebase Privacy and Security](https://firebase.google.com/support/privacy)
- [Google Privacy Policy](https://policies.google.com/privacy)

### 5.2 RevenueCat

The App integrates RevenueCat to mirror, validate, synchronize, and analyze subscription transactions. RevenueCat may process:

- A pseudonymous App User ID (including RevenueCat-generated IDs)
- App and device technical information
- Product identifiers
- Purchase and subscription history
- Transaction status, renewal status, and entitlement information
- Locale and currency information

The App does not provide RevenueCat with your name, email address, contact list, scanned code content, inventory data, or payment card details. RevenueCat does not process payment card information for this App; payments are handled by Apple.

Learn more:

- [RevenueCat Privacy Policy](https://www.revenuecat.com/privacy)
- [RevenueCat App Privacy Guidance](https://www.revenuecat.com/docs/platform-resources/apple-platform-resources/apple-app-privacy)

### 5.3 Apple App Store and StoreKit

The App uses Apple StoreKit for auto-renewable subscriptions and purchase restoration. Apple processes your Apple ID, payment method, billing, tax, receipt, and transaction information under Apple’s policies. We do not receive or store your complete payment card or bank account details.

The App may receive transaction identifiers, product identifiers, purchase dates, expiration dates, revocation status, and entitlement status required to unlock and restore premium features.

Learn more:

- [Apple Privacy Policy](https://www.apple.com/legal/privacy/)
- [Apple StoreKit](https://developer.apple.com/documentation/storekit/)

### 5.4 Open Food Facts Product Lookup

When you scan or enter an eligible numeric product barcode, the App may request product information from the Open Food Facts API. The request includes:

- The numeric barcode
- Requested product-data fields
- An App-identifying User-Agent
- Standard network information such as your IP address that is necessarily visible to the service receiving the request

Open Food Facts may return a product name, brand, package size, category, and product image URL. The App does not upload your product photos, inventory records, name, email address, or account information to Open Food Facts. Product lookup results may be cached temporarily in memory for the current App session.

Open Food Facts data is community-provided and may be incomplete or inaccurate.

Learn more:

- [Open Food Facts API Documentation](https://openfoodfacts.github.io/documentation/docs/Product-Opener/api/)
- [Open Food Facts Terms of Use](https://world.openfoodfacts.org/terms-of-use)

### 5.5 External Links and System Actions

Scanned content may let you open a website, map, phone call, message, email composer, social profile, or another installed app. These actions occur only after you select them. Once you leave the App, the destination service’s privacy policy applies.

---

### 5.6 Dynamic QR Links and QR Insights

In versions that include Dynamic QR, creating or managing a Dynamic link is optional and requires an internet connection. When you choose this feature, the App sends the link title, HTTPS destination, enabled or paused status, optional expiration and management requests to our Firebase/Google Cloud service. Ordinary static scans, camera frames, selected photos, inventory records and existing saved codes are not automatically uploaded to this service.

The service stores those link details, record timestamps and a hash of a randomly generated management credential. The credential itself is held in this device's Keychain and is not included in exported QR images, ordinary code backups or Firebase Analytics events. The hash associates the links with this device's management rights and helps enforce access and abuse limits. It is a pseudonymous identifier, not a guarantee that associated data is anonymous.

A Dynamic QR contains a public redirect URL. Anyone who has that URL or the QR image can open the current destination. You can edit its destination, pause or resume the link, set an expiration, or delete it. Public recipients' browsers also contact the destination website under that website's own privacy practices.

QR Insights stores best-effort request/open counts, up to 90 days of UTC daily aggregate counts, coarse device and browser category totals, and update timestamps. Counts represent requests rather than unique visitors or guaranteed human scans. Application records do not store raw IP addresses, raw User-Agent strings, cookies or referrers. Google Cloud infrastructure and Firebase App Check can process network and device-integrity metadata for service delivery, logging, security and abuse prevention under their own policies and configured retention. We do not use Dynamic QR destinations, titles or ownership credentials for advertising, and do not include them in Firebase Analytics events.

Management access is tied to this device's Keychain credential. There is no cloud-account or cross-device recovery for these rights. Deleting the App or losing the credential does not itself delete the online link, and can prevent you from managing it. Keep management access and delete links you no longer need before removing the App. Contact [kb.technologies.support@gmail.com](mailto:kb.technologies.support@gmail.com) for support or a privacy request. A public redirect URL alone does not prove ownership of its management rights.

Deleting a Dynamic link removes its destination and aggregate statistics from the active service and stops its public URL from redirecting. Local QR images, history and exported copies are separate. Minimal hashed ownership/quota records and creation counters remain for abuse prevention; the current service does not automatically expire these quota records. Daily count history is bounded to 90 days; lifetime aggregate counts and link details remain while the link exists. Infrastructure logs and any provider-retained copies follow provider retention and applicable obligations. We use this service data to provide link functionality, owner-facing statistics and security, not targeted advertising.

Learn more:

- [Firebase App Check](https://firebase.google.com/docs/app-check)
- [Google Cloud data processing and privacy](https://cloud.google.com/terms/cloud-privacy-notice)

---

### 5.7 Optional AI QR Artwork

AI Creator is optional, requires internet access and an active eligible Plus subscription, and is subject to available generation allowances and service capacity. Before a generation request, the App asks you to confirm that your description and selected visual style will be sent to the service. Do not include private, confidential, or sensitive information in your description.

**What is sent and why.** Our QR Inventory backend receives the art description, a predefined style, a random request identifier, Firebase App Check integrity evidence, and Apple-signed subscription evidence. We use these to generate a background, verify current access, prevent fraud, enforce allowances, and recover an interrupted request. A verified transaction may include product, purchase/expiry dates, storefront, currency and price. We do not receive payment-card or bank details. Subscription-related identifiers are pseudonymous identifiers, not a claim of anonymous data.

**AI providers.** The service requests an original background from OpenAI. After an eligible temporary provider error, it may route the description and style once to Google Gemini. These providers receive the art direction needed to produce the background; we do not send them your QR payload or scanned URL, inventory records, imported personal photos, portrait, subscription evidence, or App Check token. A genuine QR code is composed into the returned background and checked on your device. Your description and provider-generated background may be processed or retained by the provider for service delivery, safety, abuse prevention and other purposes described in its terms, privacy documentation and applicable account settings. We do not promise zero retention by these providers.

- [OpenAI API data controls](https://platform.openai.com/docs/guides/your-data)
- [Google Gemini API terms and data use](https://ai.google.dev/gemini-api/terms)
- [Google Cloud privacy notice](https://cloud.google.com/terms/cloud-privacy-notice)

**Our recovery and financial records.** Our application database does not intentionally store the raw description or signed subscription evidence. It stores a generated background, a hash binding the description/style to the request, request state, provider label, timestamps and a pseudonymous request/subscription identity for recovery and abuse prevention. Generated-result recovery is valid for up to 24 hours; these job records then become eligible for automatic deletion. Firestore TTL deletion is asynchronous, so this is not a promise that every server copy is deleted exactly at 24 hours.

We also keep pseudonymous quota and cost/funding records to enforce generation limits and prevent a reinstall, repeated request or restore from creating duplicate allowance. Daily/monthly usage counters generally become eligible for deletion after 40 days. Subscription service-window funding records become eligible after the window ends plus 7 days; aggregate financial records may remain for up to 70 days after activity, and monthly spend records until 70 days after the month ends. Bounded internal Sandbox test-allowance records may remain without automatic expiry. Infrastructure logs, backups and provider-held information follow the applicable providers' retention settings and legal obligations. Removing the App does not itself remove these server-side records.

**Local data and choices.** The App keeps a protected, backup-excluded recovery file with your description, style, request identifier and any generated background. It is cleared after that generated artwork is successfully saved, or when invalid or expired data is next accessed. A saved QR design contains the resulting image and your local QR content, not the description or signed subscription evidence. You may decline AI generation and keep using local templates and photo customization. Saving, deleting or sharing local artwork does not change copies already exported to other services. Contact us under Section 11 for requests concerning records under our control; never send us a private API key, full signed transaction, or sensitive QR content.

Descriptions, images, QR contents and raw subscription evidence are not added to our Firebase Analytics events. Existing analytics/service diagnostics may still be processed as described above, including service-integrity and network metadata used to operate and protect the backend.

---

## 6. How We Use Information

We process information described in this policy to:

- Provide scanning, code creation, library, project, inventory, import, export, and subscription features
- Perform product lookups that you request
- Save your settings and locally created content
- Validate purchases and restore premium access
- Configure features and maintain compatibility
- Understand aggregate usage and improve the App when analytics is enabled
- Prevent fraud, abuse, and technical failures
- Comply with applicable law and enforce our rights

We do not sell or rent personal data. We do not use scanned payloads, photos, contacts, calendar data, CSV content, or inventory records for targeted advertising. We do not share personal data with data brokers.

---

## 7. Data Retention and Deletion

### 7.1 Local Data

Locally stored data remains on your device until you delete individual records, clear the relevant App data, or delete the App. Deleting the App normally removes its local container and locally stored records. Files you exported outside the App must be deleted separately from their destination.

### 7.2 Online Service Data

Firebase, RevenueCat, Apple, Open Food Facts, and any destination you choose for sharing or exporting retain information according to their own policies and legal obligations. Apple purchase records may remain associated with your Apple ID even after the App is deleted so that purchases can be restored and financial obligations can be met.

For Dynamic QR link details, request aggregates, hashed quota records, device-bound management rights and deletion limitations, see Section 5.6. For AI descriptions, provider processing, generated backgrounds, recovery and pseudonymous quota/cost records, see Section 5.7. Removing the App does not automatically delete these online records.

For a privacy request concerning data under our control, contact us using Section 11. We may ask for information reasonably necessary to locate a relevant pseudonymous installation or transaction record. We cannot delete information controlled solely by Apple or a third-party destination on your behalf.

---

## 8. Security and International Processing

We use reasonable technical and organizational safeguards appropriate to the nature of the information handled by the App. Local data benefits from protections provided by iOS, including device access controls and data protection. Communications with online services use HTTPS.

No method of storage or transmission is completely secure. You are responsible for protecting access to your device and reviewing the contents of a code before opening a link or performing another action.

Third-party providers may process information in countries other than your own. Their policies describe their processing locations, safeguards, and legal bases.

---

## 9. Your Privacy Choices and Rights

Depending on your location, you may have rights to access, correct, delete, restrict, object to, or obtain a copy of personal data, and to lodge a complaint with a data-protection authority.

You can also:

- Delete saved codes, projects, or inventory records in the App
- Decline or revoke Camera, Photos, Contacts, or Calendar permission in iOS Settings
- Choose not to use AI Creator; use on-device templates/photos instead, and manage or delete saved artwork locally
- Choose not to create a Dynamic QR link; edit, pause, expire or delete existing Dynamic links while you retain management access
- Choose not to request online product lookup
- Choose not to share or export local content
- Manage or cancel subscriptions in your Apple ID subscription settings
- Delete the App to remove its local data container

To exercise a right concerning data controlled by us, email [kb.technologies.support@gmail.com](mailto:kb.technologies.support@gmail.com). We will respond within the period required by applicable law.

---

## 10. Children’s Privacy

The App is a general-purpose utility and is not directed to children under 13, or the equivalent minimum age in the relevant jurisdiction. We do not knowingly collect personal information from children. If you believe a child has provided personal information through the App or a support request, please contact us so we can evaluate and address the request.

---

## 11. Contact Information

For privacy questions, requests, or concerns, contact:

**Khoa Bảo Store**<br>
**Legal Owner:** NGUYEN DINH BAO KHOA<br>
**Email:** [kb.technologies.support@gmail.com](mailto:kb.technologies.support@gmail.com)

For Apple payment or Apple ID questions, contact [Apple Support](https://support.apple.com/contact).

---

## 12. Changes to This Privacy Policy

We may update this Privacy Policy to reflect changes to the App, third-party services, law, or our privacy practices. We will publish the updated policy at the same public location and revise the **Last Updated** date. Material changes will be communicated in the App or through another appropriate method when required by law.

Your continued use of the App after an update means the updated policy applies to your subsequent use, subject to applicable law.

---

**Thank you for using QR Inventory & Barcode Scanner.**
