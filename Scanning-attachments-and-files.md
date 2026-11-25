# Scan attachments and files

## Supported files

| Type | What PhishLens checks |
| --- | --- |
| PDF | Text and links; scanned pages are read with OCR; QR codes decoded; JavaScript, auto-run actions and forms flagged |
| Images (PNG, JPEG, GIF, WebP, BMP, TIFF) | Text read with OCR, QR codes decoded |
| Word, Excel, PowerPoint (new and old formats) | Text and links; macros, remote templates, DDE fields and ActiveX flagged |
| HTML | Text, links, login forms and password fields |
| ZIP, RAR, 7z | Every file listed; programs, scripts, shortcuts, disk images and fake extensions (`invoice.pdf.exe`) flagged; up to 5 documents inside are analysed |
| Calendar invites (.ics) | Links in the description and location, the organiser |
| Emails (.eml) | The whole email, with full headers |

Files of 10 MB at most. Programs, scripts, shortcuts and disk images are flagged by their type and never opened.

## In Gmail

Click **Scan N attachments** (**Scan attachment** for one file) under the attachment strip. Each file gets its own card:

- the verdict and the file name: **Looks safe** (green), **Probably safe, but check** (orange), **Could not look inside** (orange) or **Looks like phishing** (red), as explained in [Read a verdict](Reading-a-verdict);
- the type, size, number of pages or of files inside, number of links;
- in the orange states, a line that says why;
- the Wording and Links scores (and Sender, for an attached email);
- chips for what was found, worst first: warning signs in orange (macros, password-protected archive...), neutral ones plain (text read by OCR, links, calendar invite, old Office format);
- for archives, **Do not open** (or **Check before opening**) with the files that explain the verdict, then **Files inside**, folded.

A file type PhishLens cannot read shows **Not checked**: open it only if you were expecting it from this sender.

## In the popup (any file, any mailbox)

1. Click the PhishLens icon in the toolbar.
2. In **File**, drop a file or click to choose one: an `.eml` email or an attachment.
3. Click **Analyze**.

The result uses the file headlines: **This file looks safe**, **Probably safe, but check**, **Could not look inside this file** or **This file looks like phishing**. If you only have the text of an email, use **Paste** instead of **File**.

To get an `.eml` from Gmail: open the email, menu (three dots) then **Download message**. In Outlook on the web: open the email, then the **...** menu and **Download** (called **Save as** in some versions).

## Password-protected files

PhishLens cannot open them and says so (**encrypted archive**, **encrypted document**). A password given in the email body ("the password is 1234") is a classic way to blind mail scanners: be careful with these.
