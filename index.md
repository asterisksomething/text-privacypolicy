---
layout: default
title: Setare
description: Notebook for Life — Notes Worth Keeping
---

# Privacy Policy

**Last Updated: December 15, 2026**

Setare (called *TXT before version 1.4.1) is a notes app that keeps your notes on your devices and syncs them through your own iCloud account. It does not require an account with the developer and does not collect your personal information on servers operated by the developer. This Privacy Policy explains how information is handled when you use Setare on iPhone, iPad, Mac, and Apple Watch.

## Information We Collect

Setare does not require you to create an account and does not collect, transmit, sell, or share your personal information with the developer.

### Your Notes

Your notes are kept in Setare's library, in the app's private storage on each device: your notebooks, their pages (text you type, and the words read from your handwriting), the files attached to them (images, PDFs, voice memos, and your handwriting's strokes), and their settings. The developer has no access to them.

* **iCloud sync.** When you are signed in to iCloud, your library is synced to your other devices through Apple's iCloud service (CloudKit), in your own private iCloud storage. It is not stored on any server operated by the developer. Signed out of iCloud, your notes stay on the device.
* **Before version 1.5,** notes were plain text files in the Setare folder in your iCloud Drive. The first time you open version 1.5, Setare brings them into its library. The old files are left as they were until you choose **Settings ▸ Sync & Backup ▸ Delete Old Files**.
* **Keep a Copy in Files** (off until you turn it on, in **Settings ▸ Sync & Backup**) writes your notebooks out as plain text files, with their attachments and a picture of each page's handwriting, to **iCloud Drive ▸ Setare ▸ Copy of Notes** (or the app's folder on the device when iCloud isn't available). It is a copy for you to read, back up, or open in other apps; changes made there do not come back to Setare. Notebooks other people shared with you are left out, and an encrypted page is written still encrypted, with its title as the file's name.

Synced with your notes, so they are the same on all your devices: each notebook's settings (its title, cover, the text under **If found, please return to**, paper, fonts and layout, the order of its pages, bookmarks, and its worn look, described below), the order of the notebooks on your shelf, each page's own paper settings, which alerts you've already seen, the tags you use, your favorites, your templates, the **My Handwriting** font if you make one, pages, notebooks and attachments in **Recently Deleted**, and each page's **earlier versions**: the page as it was before each of its last changes (up to ten of a typed page, five of one with handwriting), and, when a page was changed in the same place on two devices or by two people at once, the version that was not kept on the page (a **recovered version**), kept for 30 days. A picture of each sticky note and each favorite page is synced too, so its sheet in the Library and its widget show it on every device.

Kept only on each device, in the app's private storage: a copy of each note's attachments, a search index, previews of your attachments and web links so notes open quickly, pictures of your pages so they show at once as you turn to them, what search has read in your photos, PDFs and drawings (see **Search in Photos, PDFs, and Drawings**), handwriting not yet saved to its note (never for an encrypted note), and edits made before your library has finished opening, held briefly until they are saved. These never leave the device.

### Sharing a Notebook or Sticky Note

You can share a notebook or a sticky note with other people through iCloud, each to read only or to edit. Apple's sharing sheet sends the invitation and shows who it's shared with; Setare itself does not read or store the other people's names, email addresses, or phone numbers.

People you share with receive everything in that notebook: its pages, attachments and handwriting, its cover, title and other settings (including **If found, please return to**), its bookmarks, its pages' earlier and recovered versions, and the pictures of its sticky note or favorite pages. They receive changes as you make them, and you receive theirs. Your favorites, tags, templates, and other notebooks are never shared. A notebook with an encrypted page can't be shared, and a shared notebook's pages can't be encrypted.

If you stop sharing a notebook, people who had it keep a copy of it as it was, which becomes their own. Sharing is controlled by you and by Apple's iCloud sharing; the developer is not a party to it and cannot see what is shared.

### Notifications

If you share a notebook or sticky note, or accept an invitation to one, Setare asks for permission to send notifications. When someone else changes a shared notebook, your device shows a notification with the notebook's name and the first new line (never the text of an encrypted page). These are made on your device from changes arriving through iCloud; the developer does not send them and operates no notification server. Optional — turn off **Notify Me of Changes** in a shared notebook's settings, or notifications for Setare in your device's Settings.

### Handwriting

Setare reads your handwriting using Apple's Vision framework, on your device, so search, titles and other apps have your words. Nothing is sent anywhere for this. Your strokes are saved only in your library, as described above. Apple Pencil gestures, such as double-tap and squeeze, are handled by your device and only tell Setare which action to take.

### Notebooks' Worn Look

If you turn on **Wear with Use** for a notebook, Setare counts how often that notebook is opened and closed, its page turns, and how much its cover has been rubbed, along with when it became a notebook. These counts are kept in the notebook's settings in your library (and so reach anyone the notebook is shared with), each device's separately, and are used only to draw the notebook's worn cover. Setare never uses health, motion, or location data for this.

### Encrypted Notes

You can encrypt any note except your scratchpad, or a whole notebook, which encrypts each new page in it as it's first saved. A note's text, handwriting, and attachments are encrypted on your device before they are saved or synced (with AES-GCM and a 256-bit key of its own for each note), so what is kept in iCloud, and in **Keep a Copy in Files**, can't be read without your key. The note's **title** (its first line) is not encrypted, and stays readable.

* **Your notes key**, which the key for each note is made from, is kept in your device's keychain. When iCloud Keychain is on, Apple syncs it, end-to-end encrypted, to your other devices, so they can open your encrypted notes too.
* **Your notes password** is never stored. A copy of your notes key, locked with your password, is kept with your library and synced with it through iCloud, so a device without the key can open encrypted notes once you type the password. The developer cannot see or recover your notes password, and cannot open your encrypted notes.
* **While a note is unlocked**, its text is decrypted only in the app's memory, and its attachments are decrypted into the app's private cache on that device so they can be shown. Those copies, and any made to share or preview the note while it was unlocked, are deleted when the note locks. No previews of an encrypted note's attachments are kept.
* **When you encrypt a note**, Setare deletes its unencrypted attachments from your library (they don't go to Recently Deleted) and its earlier versions, on all your devices as they sync. Copies made before the note was encrypted aren't changed: a backup, a copy in another app, the old files from before version 1.5, or **Keep a Copy in Files** until it is next written.
* **Encrypted notes are left out** of Spotlight, widgets, Siri and Shortcuts, and the share sheet's list of notes. Search in Setare finds them by title only, or not at all if you turn off **Show Titles** in **Settings → Encrypted Notes**.

Turning encryption off saves the note and its attachments unencrypted again.

### Face ID and Touch ID

Setare can unlock encrypted notes with Face ID, Touch ID, or your device passcode. Apple's operating system handles this: Setare is told only whether it succeeded, and never receives your face, fingerprint, or passcode data. Optional — turn off **Use Face ID** (or **Use Touch ID**) in **Settings → Encrypted Notes** to use your notes password instead.

### Microphone and Speech Recognition

Setare asks for access to your microphone for two optional features:

* **Dictation** types what you say into a note. The microphone listens only while you are dictating, and the audio is not saved.
* **Voice memos** record audio that you choose to attach to a note. The recording is saved as an audio file with that note, like any other attachment.

Apple's speech recognition turns your words into text, both for dictation and when you choose **Audio + Transcript** or **Add Transcript Below** for a voice memo. Depending on your device and settings, Apple may process the audio on your device or on Apple's servers; Setare asks for on-device recognition wherever it is available. Optional — controlled in Settings.

### Camera and Photos

Setare asks for access to your camera so you can take a photo, scan a document, or scan text straight into a note. Photos from your library are chosen through Apple's photo picker, which shares only the items you select — Setare cannot browse your library and does not ask for photo library access. Pictures and scans you add are saved as attachments with the note. Optional — controlled in Settings.

### Text Recognition

When you use **Extract Text**, write by hand, or import a photo or scanned PDF, Setare reads the text in the image or handwriting using Apple's Vision framework, on your device. Nothing is sent anywhere for this.

### Search in Photos, PDFs, and Drawings

So search can find them, Setare reads the text in your notes' photos, scans and PDFs, and notes what each photo shows (words such as "dog" or "beach"), using Apple's Vision framework on your device. Where Apple Intelligence is turned on, the model on your device also describes each photo, and what you've drawn on a page, in a sentence and a few keywords. This happens in the background, and nothing is sent anywhere for it.

What is read or described is kept in the app's private storage on that device only: it is not added to your notes' files and is not synced through iCloud, so each device reads its own copies. It is removed once the photo, file or page it came from is deleted or its note is encrypted. Encrypted notes' attachments and drawings are never read or described.

### Content from Other Apps

When you share text, links, images, or recordings to Setare from another app's share sheet, Setare receives only what you share. Until the app adds it to a note, it is held in storage that only Setare and its extensions can use on that device; it is then saved like any other note. The share sheet lists your notebooks' names so you can choose where it goes.

### Currency Conversions

If a note uses calculations (#calc) and converts between currencies, Setare downloads the European Central Bank's public daily exchange rates, at most about once a day. The request contains no information about you or your notes, and the rates are kept on your device.

Depending on when you use it, the rates may not be the most up to date. The European Central Bank publishes its reference rates once per working day (not on weekends or its holidays), Setare checks for new rates only after its copy is about a day old, and when you're offline it uses the last rates it downloaded. Tapping a currency answer shows the date of the rates it used. The rates are for information only and are not suitable for financial transactions. Setare is not affiliated with or endorsed by the European Central Bank, and cannot guarantee that the rates will be available, complete, or accurate.

### Links and Note Previews

A web link in a note is opened in your browser only when you tap it.

A web link that is alone on its own line is shown as a **preview card** (Small unless you choose another size, or when it was shared with one). To draw the card, Setare uses Apple's LinkPresentation framework to fetch the page's title, picture, and icon from that website, once, when the note is first shown on a device, and keeps them in the app's cache on that device so the card shows offline. This happens without your tapping the link, including for links in a notebook someone shared with you. To stop a link being fetched, choose **Link Only** in its **Preview** menu, or keep it inside a sentence. Likewise, when you share a link to Setare from an app that doesn't give the page's title, Setare reads the title from the website. As with visiting a website in your browser, the website can see that request, including your device's IP address. Nothing about you or your notes is sent with it. A link inside a sentence, or one set to **Link Only**, is never fetched.

Note previews and exports never fetch remote images or other content.

### Spotlight Search

Setare adds your notes to Apple's on-device Spotlight index so you can find them from your device's search. Encrypted notes are never added. The index is maintained by the operating system on that device and stays on it. To keep Setare's notes out of search, turn off Setare in your device's search settings (on iPhone and iPad, Settings ▸ Apps ▸ Setare ▸ Search).

### Widgets, Controls, and Siri

Widgets and Control Center controls can show your note titles and the beginning of your notes. To make this possible, Setare keeps a small summary of your notes in storage shared between the app and its widgets on the same device. For a sticky note in the **Sticky Notes** widget, this includes a picture of the note. The summary stays on your device (a sticky note's picture also syncs with the note, as described above) and is visible wherever you have chosen to show a widget, including the Lock Screen. Encrypted notes are never included.

Siri and Shortcuts can create, find, and add to notes when you ask them to. Anything Siri or a shortcut passes to Setare is saved as a note in your library. They can't find or read encrypted notes, and anything sent to one is saved as a new note instead.

### Apple Watch

Your iPhone sends the Watch your scratchpad and the settings it needs, such as your accent color and where new notes go, over their direct connection. Notes you dictate or type on the Watch, and checklist items you tick there, are sent to your iPhone the same way; when your iPhone isn't nearby, watchOS holds them on the Watch until it is. Nothing from the Watch goes through the developer.

### Mac

On the Mac, Setare can open at login, add an item to the menu bar, and show its window with a keyboard shortcut you choose. These are optional settings stored on your Mac.

### Analytics and Crash Reports

Apple may collect diagnostic, usage, and crash information as part of its operating systems and services, depending on the privacy and analytics settings you have selected on your device. Setare does not use any third-party analytics, advertising, or tracking service. The developer may receive diagnostic or analytics information made available by Apple to identify problems, improve reliability, and improve the app.

## How We Use Information

Because Setare does not collect personal information on developer-operated servers, we do not use your personal information for advertising, profiling, or marketing.

Diagnostic and analytics information made available by Apple may be used to diagnose crashes, fix bugs, improve performance, and improve Setare.

## Data Sharing and Sale

Setare does not sell your personal information and does not share your notes or other personal information with advertisers, data brokers, or other third parties.

## Data Retention and Deletion

Your notes stay in your library until you delete them. Deleted pages, notebooks, and attachments removed from pages move to **Recently Deleted** for 30 days so you can restore them, and are then removed automatically, from iCloud too. A page's earlier versions are replaced as newer ones are kept, recovered versions are removed after 30 days, and all of a page's versions go when the page is deleted for good. Notes recovered before version 1.5 (**Recovered Notes**) stay until you delete them. Attachment previews on a device are removed when the attachment is deleted, or when they take more than about 150 MB, and the system may also clear them, and link previews, to free space.

The files from before version 1.5 stay in your iCloud Drive until you choose **Delete Old Files**, and **Keep a Copy in Files**' copy stays until you delete it in Files or Finder.

Data stored in iCloud can be removed through the controls Apple provides, such as your Apple account's iCloud storage settings. Deleting the app may remove data stored on the device, but does not remove your notes from iCloud. A notebook you shared stays with the people it was shared with, as described above.

## Security

Setare is designed to minimize the collection and transmission of personal information. Your notes are protected by the security of your device and, in iCloud, by Apple's iCloud encryption. Whether iCloud data is end-to-end encrypted depends on Apple and on your Apple account's settings, such as Advanced Data Protection. Notes you encrypt in Setare are also encrypted by the app itself (see **Encrypted Notes**). If you forget your notes password and your notes key isn't in your iCloud Keychain, your encrypted notes can't be opened, and the developer can't recover them. No method of electronic storage or transmission can be guaranteed to be completely secure.

## Children's Privacy

Setare does not collect personal information from children or maintain user accounts or developer-operated databases containing children's personal information.

## Your Privacy Rights

Because Setare does not maintain a developer-operated database of users' personal information, the developer generally does not possess personal information that can be accessed, corrected, exported, or deleted on a user's behalf — this includes rights described under laws such as the EU/UK General Data Protection Regulation (GDPR) and the California Consumer Privacy Act (CCPA). Your notes are in your own library and your own iCloud storage, which you can view, export, or delete at any time.

If you have questions about privacy or believe information has been collected by Setare unexpectedly, you may contact us using the information below.

## Changes to This Privacy Policy

We may update this Privacy Policy from time to time to reflect changes to Setare, applicable laws, or the services the app uses. Any changes will be posted on this page, and the "Last Updated" date at the top of this policy will be revised accordingly.

## Contact Us

If you have questions about this Privacy Policy, contact us at [duesomethingapp@gmail.com](mailto:duesomethingapp@gmail.com?subject=Setare). Please include **Setare** in the subject line, since this address is shared with our other app, Due Something. The email link fills it in for you.
