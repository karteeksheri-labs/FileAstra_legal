---
title: Privacy Policy
heading: FileAstra Privacy Policy
description: How FileAstra handles your files and information.
---

Effective date: 13 December 2026  
Last updated: 15 December 2026
{: .meta}

Your documents are yours. FileAstra processes the files you choose on your iPhone or iPad. It does not upload them to a FileAstra server, because FileAstra does not operate one. You do not need a FileAstra account. The app contains no advertising, no third-party analytics or crash-reporting SDKs, and no cross-app tracking.

This policy explains what the app handles on your device, the limited situations in which information can leave your device, how long information is kept, and the choices and rights you have. Section 15 gives a short summary.

<nav class="toc" markdown="1">

**Contents**

* TOC
{:toc}

</nav>

## 1. Who we are and how to contact us

FileAstra is operated by Karteek Sheri, an individual developer based in India. In this policy, "FileAstra," "we," "us," and "our" refer to Karteek Sheri as the operator of the app.

For privacy questions, requests about your personal information, or complaints, contact:

Karteek Sheri  
FileAstra operator, privacy contact, and grievance contact  
Email: karteeksheri.labs@gmail.com  
Country: India

This policy covers the FileAstra iOS and iPadOS app, its share extension, its Shortcuts actions, and support communications with us. It does not cover the separate practices of Apple, email providers, social networks, file providers, or the apps and people you choose to share files with. It also does not cover any website that hosts this policy.

## 2. The short version of how FileAstra works

- FileAstra contains no code that sends your documents, photos, scans, extracted text, signatures, or passwords to us or to any server.
- The app has no account system, no advertising, no analytics service, no remote configuration, and no server of its own for licence or purchase checks.
- Tools run with Apple's on-device frameworks. Examples include Vision for text recognition, face framing, and document detection, PDFKit for PDF work, and Core Image and ImageIO for image processing.
- The app's network activity is limited to the following: Apple's App Store services for purchases, prices, and your App Store country, Apple's file providers when you open a file stored in the cloud, and links or apps you choose to open.
- On the purchase screen, the app checks on your device whether a network connection is available, so it can load App Store prices when you reconnect. This check does not contact any server.
- FileAstra works in Airplane Mode for files already on your device.

## 3. Information processed on your device

To carry out the tools you use, FileAstra accesses the content you choose to scan, import, create, or edit. This may include:

- Photos, screenshots, Live Photo frames, camera scans, PDFs, and supported documents such as text, RTF, HTML, Markdown, Word, Excel, PowerPoint, Pages, Numbers, and Keynote files.
- Text recognized from images or documents, table contents, PDF form entries, annotations, redactions, and edits.
- Handwritten signatures you draw or capture.
- File information such as names, sizes, formats, page counts, permissions, and timestamps.
- Metadata already contained in selected files, such as camera details, capture dates, and embedded location information.
- Passwords you enter to add password protection to a PDF or remove it.

Files can contain sensitive information, including identity documents, financial records, health information, biometric-looking images such as photos of faces, and signatures. FileAstra processes that information only as part of content you select. We do not receive it, keep a central copy of it, or use it for any purpose of our own.

We do not use your files or their contents to train artificial-intelligence or machine-learning models. We do not send them to any artificial-intelligence service.

Specific features:

**Text Extractor, Table to Sheet, and searchable PDFs.** These use Apple's on-device text recognition. Recognized text stays on your device unless you copy, export, or share it.

**File Guide.** When you open a file in File Guide, from another app, or with "Edit with FileAstra," the app checks the file's type and basic properties to suggest a suitable tool. Those properties include whether a PDF is locked and what it permits, plus a first-page preview. This check happens locally.

**Docs to PDF.** Documents are rendered locally in a restricted, temporary web view. JavaScript is disabled. Requests to internet addresses are blocked. Only the local file you chose is loaded, and the web view does not keep cookies or website data.

**Passport Photo.** To frame a portrait and check that only one person is in the frame, the app uses Apple's on-device face and subject detection. That detection locates the face and facial landmarks in the image. FileAstra does not perform facial recognition or identify anyone. It does not create, store, or share face templates, faceprints, or other biometric identifiers. The detection results are used only for that edit and are discarded after processing.

**Camera Scanner.** The camera feed is analysed locally to find document edges, steady the capture, improve low-light scans, and detect QR codes or barcodes. If the scanner detects a web link, it shows a button. The link opens only if you tap that button. The camera feed is not recorded or uploaded.

**Wipe Metadata and Privacy Blackout.** These create new copies with metadata removed or areas redacted. They do not change your original files.

**Embedded location.** Location information inside a selected file may be read, shown, or removed when a tool needs it. FileAstra does not request access to your device's location.

**Passwords.** PDF passwords are used on your device only for the operation you request. FileAstra does not send passwords to us. It does not store them in app preferences, saved Tasks, or the Files tab. The password fields in PDF Password are cleared after a successful operation. An unlocked output is a separate copy without the original password protection. A protected output keeps only the password you set. We cannot recover a password you forget.

## 4. Information stored on your device

FileAstra keeps the following information in its own storage on your device so that features work. None of it is sent to us.

- **Preferences.** This covers appearance, grid or list view, Auto-Clean, notifications, scanner options, job and multitasking settings, and similar choices.
- **Tasks and Jobs.** This covers custom multi-step Task definitions, which contain tool steps but not files or passwords. It also covers basic status for interrupted jobs: the tool and title only, without file contents or file paths.
- **Files tab records.** Each record holds an identifier, the file location, the tool that produced the file, and the time it was created. Generated files are kept in local app storage so you can find, preview, export, and delete them.
- **Incoming files.** When you open a file in FileAstra from the share sheet, Open In, or the "Edit with FileAstra" shortcut, the app keeps a copy in the Files tab under InputFiles, whether or not you edit it. The copy may contain sensitive details, even if you later remove metadata or black out part of the document in a separate result. Clearing temporary files and Auto-Clean do not delete InputFiles. Delete the copy in Files or use Purge All.
- **Saved signatures.** Fill & Sign can save up to five signatures for reuse.
- **My Info.** Fill & Sign can save details you choose to enter, such as your name, email address, phone number, and address, to fill forms faster.
- **Scanner drafts.** An unfinished camera scan may be kept locally so you can resume it. It is removed when you finish or discard the scan, or when you use Purge All.
- **Free task credits.** The remaining number of free Pro exports is stored in the device Keychain. It is marked "this device only." It does not sync through iCloud Keychain and is not restored to a different device. A pending balance may be kept temporarily in app preferences until the Keychain update succeeds. Like other Keychain items, this counter may remain on the device after the app is deleted. The counter includes the balance and random IDs for counted exports. FileAstra also stores matching local receipt markers so an interrupted export is counted only once. These IDs contain no filenames, document contents or payment details.
- **Purchase records.** Your Pro access is checked through Apple's StoreKit and is not stored as a separate FileAstra account record. To support purchases, the app keeps these small records in app preferences:
  - **Pending purchases.** When a purchase is waiting for approval, such as Ask to Buy, the app stores the time of the request and the identifier of the product's most recent App Store transaction, so it can tell when the purchase completes.
  - **Saved prices.** After the App Store provides prices, the app saves each plan's formatted price (for example, "$2.99"), your App Store country code (for example, "USA"), and the time they were fetched. These are shown only while the App Store cannot be reached, for up to 30 days and only for the same App Store country. Purchases always use current App Store prices.
  - **Week Pass timing.** To measure Week Pass time reliably offline, the app stores a time record made of a date, the device's uptime, and an identifier that iOS generates for the current device start-up and replaces at every restart. It is used only to calculate remaining Week Pass time and is never used to identify you or your device.

Saved signatures and My Info are written with iOS "complete" file protection. That means they are encrypted while your device is locked.

The share extension copies files you share into storage that only FileAstra and its own extension can access, so the main app can receive them. If an import fails, the share can stay queued so you can retry it or discard it. Discarding a queued share does not delete copies already saved in the Files tab.

Shortcuts actions process the input you provide and return the result to your shortcut. The actions are Convert Images to PDF, Compress PDF Under Target KB, Strip Photo Metadata (EXIF), and Edit with FileAstra. Other actions in that shortcut handle the result under their own rules.

## 5. Permissions and your choices

**Camera.** Used when you choose to scan documents, capture ID cards, capture a signature, or take photos inside a tool.

**Photos.** FileAstra uses Apple's photo picker to import only the photos you select. Separately, the app may:

- Ask for add-only access to save finished images to your library. Saved copies keep the original capture date where available.
- Use read access, if you grant it, to read a Live Photo's motion when you choose a frame.
- Use read access, if you have already granted it, to read the original filename of a photo you picked.

FileAstra does not scan, index, or upload your photo library.

**Files.** Apple's document picker lets you choose files to open and places to save exported copies. When you open a file in place from another app, FileAstra reads it there. Edits are saved as separate copies, not over your original. A file provider such as iCloud Drive may download a selected file so it is available on your device.

**Notifications.** Optional and off by default. When enabled, notifications are scheduled locally, for example "Image to PDF complete." They do not include file names or contents. FileAstra does not use a push-notification server.

**Clipboard.** FileAstra writes to the clipboard only when you tap a Copy action, and it does not read your clipboard. Apps you paste into, and Apple's Universal Clipboard where enabled, may receive what you copy.

**Background processing.** When enabled in Multitasking settings, a job you started may continue briefly after you leave the app, as iOS allows. This processing is still local.

You can decline optional permissions, and you can change camera, photo, and notification permissions at any time in iOS Settings. Features that need a denied permission will be unavailable until you allow it. Revoking a permission does not delete copies already imported or exported.

## 6. Purchases and Apple services

Apple processes in-app purchases, subscriptions, and restores through the App Store. FileAstra uses Apple's StoreKit framework on your device to check which products you own. That framework provides product identifiers, transaction and purchase dates, expiration or renewal status, and revocation status.

We do not receive your name, email address, payment-card details, billing address, or Apple Account password. FileAstra does not send transactions to a server of its own. Apple may give developers sales and subscription reports through App Store Connect. We use those reports only for accounting, tax, fraud and refund handling, and running the business. Apple handles payment information and purchase records under its own policies.

You manage or cancel subscriptions in your Apple Account settings, and FileAstra can open that page for you. Deleting the app does not cancel a subscription.

Apple's App Store privacy information:  
<https://www.apple.com/legal/privacy/data/en/app-store/>

## 7. Diagnostics, advertising, and tracking

FileAstra does not include third-party advertising, analytics, attribution, session-recording, or crash-reporting SDKs. The app does not log the names or contents of your files.

We do not:

- sell personal information
- share personal information for cross-context behavioural or targeted advertising
- access the advertising identifier
- use device identifiers to recognise you
- build profiles about you
- track you across other companies' apps or websites

App Tracking Transparency is not requested because no tracking takes place.

If you choose to share analytics with app developers in iOS, Apple may give us crash reports, performance data, and aggregated usage statistics through its developer services. That data does not include your documents. We use it only to find and fix reliability problems. You can control this in Settings > Privacy & Security > Analytics & Improvements. Apple's explanation:  
<https://www.apple.com/legal/privacy/data/en/app-analytics/>

## 8. When information leaves your device

Information leaves your device only in the following situations.

**Saving and sharing.** When you save to Photos or Files, share with another app or person, use AirDrop, or return a result to a shortcut, you choose the destination. That destination may sync or upload the copy. Examples are iCloud Photos, iCloud Drive, or another file provider, each acting under its own settings. We do not control copies after you export them.

**Contacting support.** If you email us, we receive whatever you choose to send: your email address, any name you provide, your message, and any attachments.

The in-app support option prepares a draft that you review before sending. The draft includes the app version, build number, iOS version, and device model, and you can edit or delete these. To offer you a choice of mail app, FileAstra checks on your device whether Gmail, Outlook, Spark, or Yahoo Mail is installed. This check is not sent anywhere. The email provider you send with, and the one we use (Google Gmail), process messages under their own terms. Google's privacy policy:  
<https://policies.google.com/privacy>

Please do not send passwords, identity documents, or unredacted sensitive files unless they are truly needed. A description or a redacted example is usually enough.

**External links.** Opening a link, such as this policy, Apple's subscription page, our Instagram page, or a link found by the scanner, opens your browser or the relevant app. Like any website visit, this reveals connection information such as your IP address to that website, which handles it under its own policy.

**Legal requirements.** We may disclose information we actually hold, such as support emails, if the law requires it, if a valid legal process requires it, or if it is necessary to establish, exercise, or defend legal claims. We cannot disclose files that stay only on your device, because we never receive them.

**Business transfer.** If FileAstra is transferred to another operator, any support correspondence we hold may be transferred with it. It would remain protected under this policy or a policy that is at least as protective. We would give notice as described in section 14.

## 9. Storage, retention, and deletion

On your device

**Working files.** FileAstra creates temporary inputs, previews, and outputs while processing. They are removed by cleanup when no longer needed. At startup, the app also removes working files and abandoned share-extension imports that are older than 24 hours. Share imports you have not yet accepted or dismissed are kept until you act on them or use Purge All. Cleanup waits while files are being processed, edited, previewed, or shared. Interruptions, device suspension, or errors can delay it. This is not a promise that every file is deleted exactly 24 hours after creation.

**Files tab.** Generated results and incoming copies under InputFiles stay in local app storage until you delete them. The Files tab is not a backup service, so save important results to a destination you control.

Your deletion controls:

- Delete individual results or incoming copies in the Files tab, or use Purge All to remove all generated results, incoming copies and working files.
- Use the cache-clearing control in Settings to remove working files. This leaves saved results and InputFiles copies in place.
- Turn on Auto-Clean on Exit, which is off by default, to clear working files when FileAstra moves to the background. It waits until open tools are closed.
- Delete saved signatures in Fill & Sign's signature manager, and edit or clear My Info in Fill & Sign. You can also delete My Info in the Files tab, under Fill & Sign › My Info, without clearing the temporary cache.
- Delete custom Tasks you no longer need.

Purge All also removes scanner drafts and shared files you have not yet accepted. Both Purge All and the cache-clearing control also remove My Info. Neither removes saved signatures, preferences, Task definitions, the free-credit counter and its receipts, or purchases.

Deleting the app (not offloading it) removes its local app data as managed by iOS. The exception is Keychain items such as the free-credit counter, which iOS may keep. Deleting the app does not delete:

- your original files
- copies exported to Photos or Files
- copies held by recipients
- Apple purchase records
- existing device backups

**Backups.** FileAstra excludes the following from iCloud and computer backups: working files, the Files tab storage, share imports, scanner drafts, saved signatures, and My Info. App preferences, including the purchase records described in section 4, and Task definitions may be included in device backups under your iOS settings. The free-credit counter is not transferred to another device.

Local deletion uses the operating system's normal file deletion. It cannot guarantee forensic erasure from flash storage, existing backups, or services you exported to.

Information we hold

We keep support correspondence only as long as needed to handle your request and any follow-up, and to meet legal, tax, or dispute-resolution obligations. Diagnostic information is kept only as long as needed to investigate and confirm a fix. Apple decides how long data is kept within its own services. You can ask us to delete information you sent us, and we will explain any retention the law requires.

## 10. Security

FileAstra relies on iOS app sandboxing and platform data protection to limit access to its local files:

- Saved signatures and My Info use complete file protection, so they cannot be read while the device is locked.
- Working files, share imports, and scanner drafts use "complete unless open" protection. They become unreadable shortly after the device locks, except files that a running task already has open.
- Files tab results and other app files use the iOS default data protection, which encrypts them until the device is first unlocked after a restart. This lets jobs you started finish in the background.

The share extension can reach only the storage shared with FileAstra.

FileAstra does not operate remote document storage, so there is no FileAstra server for your documents to be breached from. Your device's security also depends on things you control, such as your passcode, iOS updates, backups, and where you export files.

Wipe Metadata and redaction work on new copies. They do not remove information from originals, earlier exports, backups, or copies already shared. Removing metadata does not remove information visible in an image. Always review the finished copy before sharing sensitive material.

No method of storage or transmission is completely secure. FileAstra is not an independently encrypted vault, and closing the app does not immediately destroy every copy.

If we become aware of a security incident affecting personal information we hold, such as support correspondence, we will take reasonable steps to contain it. We will notify affected people and authorities where the law requires.

## 11. Your privacy rights

Files that stay on your device are under your control through the app and iOS. We cannot see, retrieve, correct, or delete them remotely.

For information you have sent us, you can contact karteeksheri.labs@gmail.com to:

- access the information or get a copy of it
- correct it, update it, or complete it
- delete it
- withdraw consent where processing relies on consent, without affecting processing that already happened
- object to processing based on legitimate interests, or restrict processing
- receive the information in a portable format, where applicable
- nominate a person to exercise your rights if you die or become incapacitated, where the law provides for this
- raise a grievance or complaint

Region-specific information:

- India (Digital Personal Data Protection Act, 2023). You may exercise the rights above. Our grievance contact is the email address in section 1. If you are not satisfied with our response, you may approach the Data Protection Board of India once its procedures apply.
- European Economic Area, United Kingdom, and Switzerland. Where we process personal information we hold, we rely on the following legal bases:
  - performing our service to you, for example answering a support request
  - legal obligations
  - your consent, where required
  - our legitimate interests in supporting users, keeping FileAstra reliable, and protecting legal rights
  You may complain to your local data-protection authority.
- **California and other US states.** We do not sell or share personal information as those laws define the terms. We do not use or disclose sensitive personal information to infer characteristics about you. We will not discriminate against you for exercising your rights. Because we do not sell, share, or track, there is no opt-out to make, and the app does not need to act on Global Privacy Control or Do Not Track signals.

We respond within the time the applicable law requires. We may ask for reasonable information to confirm that a request concerns you. Please do not send a password or a full identity document with your first request. If we cannot meet a request, we will explain why and tell you your options.

FileAstra does not make automated decisions about you that have legal or similarly significant effects.

## 12. International processing

Document processing happens on your device. If you contact us, your correspondence may be accessed from India and stored by our email provider in other countries. Apple and the services you choose for sharing may process information internationally under their own arrangements. Where the law requires safeguards for transfers we are responsible for, we apply them. Contact us for details.

## 13. Children

FileAstra is a general-purpose document utility and is not directed at children. It has no accounts, does not ask for age or birth date, has no advertising, and does not profile anyone.

We do not knowingly collect personal information from children through support. Where the law sets a minimum age, such as 18 in India, 13 in the United States, or the applicable age in the EEA or UK, that age applies. If a child has sent us personal information, a parent or guardian can ask us to delete it, and we will do so. Documents that remain on a device can be removed with the deletion controls in section 9.

## 14. Changes to this policy

We may update this policy when the app, our practices, or the law changes. We will change the "Last updated" date and publish the revised policy at the link shown in the app. For material changes, we will also give notice in the app or in the App Store release notes. We will ask for your consent where the law requires it before using information in a new way. Earlier versions are available on request.

## 15. Summary

- Your documents, photos, scans, signatures, and passwords are processed on your device and are never sent to us.
- No account, no ads, no analytics or tracking SDKs, no selling or sharing of personal information.
- Information leaves your device only when you export, share, open a link, use Apple services such as the App Store or iCloud, or email us.
- Purchase helper records, such as saved App Store prices and Week Pass timing, stay on your device and are never sent to us.
- Incoming files saved under InputFiles stay on your device until you delete them, even after you clear temporary files or create a redacted copy.
- You can delete local data in the app, and deleting the app removes its local data apart from the Keychain item described in section 9.
- Contact karteeksheri.labs@gmail.com for any privacy question or request. You may use the subject "FileAstra Privacy." You do not need to attach any document from the app.

This policy is provided in English. If it is translated and the versions conflict, the English version applies to the extent the law allows.
