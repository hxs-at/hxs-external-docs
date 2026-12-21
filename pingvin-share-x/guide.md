# Fileshare (Pingvin Share X): user guide

The Fileshare that HXS runs for your company lets you send large files to customers and partners by link, without e-mail attachments and without a free public service. The other way round, you can ask others to upload files to you. The Fileshare is based on [Pingvin Share X](https://github.com/smp46/pingvin-share-x).

Your company decides the logo, colours, sign-in and limits. Some parts of this guide may therefore look different or be named differently for you.

*Deutsche Fassung: [Anleitung](anleitung.md).* The screenshots show the German interface; the buttons are in the same places in English.

## Contents

1. [Signing in](#1-signing-in)
2. [Uploading files](#2-uploading-files)
3. [Creating a share and sending the link](#3-creating-a-share-and-sending-the-link)
4. [Expiry and password protection](#4-expiry-and-password-protection)
5. [What recipients see](#5-what-recipients-see)
6. [Managing your shares](#6-managing-your-shares)
7. [Requesting files (reverse share)](#7-requesting-files-reverse-share)
8. [Limits: size, duration, data volume](#8-limits-size-duration-data-volume)
9. [Data protection and security](#9-data-protection-and-security)
10. [Frequently asked questions](#10-frequently-asked-questions)

---

## 1. Signing in

- Open the address you received from your IT department.
- Click **Microsoft** and sign in with your **Microsoft work account** (the same as for Outlook or Teams). You do not need a separate password for the Fileshare.
- The e-mail and password fields above are for administrators only.
- To change the language or colour scheme (light, dark): person icon at the top right → **My account**.

![Sign-in page with the Microsoft button](images/anmelden.png)

Only people from your company can sign in. Anyone who only receives your files does not need an account (section 5).

## 2. Uploading files

- After signing in you see the **Upload** page.
- Drag the files into the field, or click into it and select them. **Upload folder** adds a whole folder, **Ctrl + V** pastes files from the clipboard.
- The files appear in a list below. The red bin removes a file again.
- When all files are there, click **Share** at the top right.

![Two files selected for upload](images/dateien-hochladen.png)

All files of a share have one link. For different recipients with different files, create separate shares.

## 3. Creating a share and sending the link

**Share** opens the **Create Share** window:

- **Link**: the end of the link. It is generated at random and should stay that way, so nobody can guess the link.
- **Expiration**: how long the link works (section 4).
- **Name and description**: a name for the share and a note the recipients see above the files (e.g. "Documents for our meeting on the 15th").
- **Email recipients**: addresses the Fileshare sends the link to by e-mail. You can also leave the field empty and send the link yourself. A password is never part of this e-mail (section 4). Switch on **Restrict access to these recipients only** just for recipients who can sign in to the Fileshare (colleagues from your company): they then have to sign in. External recipients have no account and could not open the share.
- **Security options**: password and maximum views (section 4).

**Share** at the bottom uploads the files. For large files you see the progress in the list; keep the window open until the upload is done.

Then **Share ready** shows the link. The icons on the right of the field open the link, copy it or show a QR code.

![Share ready: link to copy](images/freigabe-bereit.png)

## 4. Expiry and password protection

![Create Share with the security options](images/freigabe-erstellen.png)

- **Expiration**: number and unit (minutes, hours, days, weeks, months). The exact expiry date is shown below. After it the link stops working and the files are deleted. Your company sets the longest possible duration.
- **Password protection**: with a password, only people with the link **and** the password see the files. **Generate** creates a strong password. The password is not in the e-mail to the recipients. Send it through another channel than the link, e.g. by text message or phone.
- **Maximum views**: after this many views the link stops working. Empty means unlimited.

For confidential documents: a short expiry and a password.

## 5. What recipients see

- Recipients open the link in their browser. They need **no account** and no software.
- If the share has a password, the page asks for it first.
- They see the name of the share, your note and the list of files.
- **Download all** downloads all files as one ZIP file. The icons next to each file: **eye** = preview (e.g. PDF, images), **chain** = link to this one file, **arrow** = download only this file.

![Recipient view: file list with download](images/empfaenger-ansicht.png)

If you entered e-mail recipients, they get an e-mail with your name, the link and the expiry date. The sender is the Fileshare's address, not your own.

## 6. Managing your shares

The **chain icon** at the top right → **My shares** lists all your shares with visitors and expiry date.

![My shares with the buttons for each share](images/meine-freigaben.png)

The buttons for each share, from the left:

- **Edit**: add or remove files, then **Save**. The expiry cannot be extended; create a new share for that.
- **Info**: details of the share.
- **Copy link**.
- **Delete**: the link stops working at once and the files are deleted. Feel free to delete shares you no longer need before they expire.

## 7. Requesting files (reverse share)

If someone should send you files, for example a customer sending photos or documents, create an upload link:

1. **Chain icon** at the top right → **Reverse shares** (German: *Datei Anfrage*) → **Create**.
2. Set the expiry, the **Max share size** and the **Max uses** (how often the link may be used to upload).
3. Switch on **Send email notifications** if you want an e-mail as soon as something was uploaded.
4. **Simple mode**: the person uploading only enters a name and a description. Without simple mode they can also set the expiry, a password and e-mail recipients, as for a normal share.
5. Switch off **Public access** if only you and the person uploading should see the files.
6. **Create** and send the link to the person. They need no account.

**Caution:** simple mode **and** public access together make a share that anyone with the link can open, without a password, because the person uploading cannot set one. For confidential documents, switch public access off.

![Create reverse share: settings](images/datei-anfrage.png)

The uploaded files are listed under **Reverse shares**, with the request they came through.

## 8. Limits: size, duration, data volume

- **Size**: the largest allowed share is shown in the upload field, usually 20 GB.
- **Duration**: your company sets the longest expiry. After expiry the files are deleted; the Fileshare is not an archive. Keep the originals in your own storage.
- **Data volume**: your company has a monthly data volume. What recipients download counts towards it: a large file downloaded by ten people counts ten times. Your IT department answers questions about it.
- **Malware**: every uploaded file is checked for viruses and other malware automatically. An infected file cannot be downloaded.

## 9. Data protection and security

- HXS runs the Fileshare for your company in a data centre in the EU. The files are stored encrypted and transferred encrypted.
- **Anyone with the link can download the files.** Send links only to the right people and protect confidential files with a password.
- Keep the expiry as short as possible and delete shares that are done.
- Share personal data only as far as the task needs it. Your company's internal policies apply; if in doubt, ask your IT department or your data protection officer.

## 10. Frequently asked questions

**The recipient did not get an e-mail.**
Ask them to check their spam folder. You can also send the link yourself: **My shares** → **Copy link**.

**The link does not work any more.**
The share has expired, was deleted or reached its maximum views. Create a new share.

**I want to make a share valid for longer.**
That is not possible afterwards. Create a new share with the files and send the new link.

**The upload stops or takes very long.**
Large files need a stable connection. Keep the window open and try again if it stops, ideally in the office network or on a cable instead of Wi-Fi.

**A file cannot be downloaded.**
The malware check found it infected and blocked it. Contact your IT department if you are sure the file is fine.

**Does the recipient need to sign in?**
No. Only people who share or request files sign in.

**I cannot get in.**
Sign-in uses your Microsoft work account. Contact your IT department if sign-in does not work there or you have no access to the Fileshare.
