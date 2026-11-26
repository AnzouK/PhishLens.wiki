# PhishLens user guide

PhishLens is a browser extension (Chrome and other Chromium browsers, Firefox 140 or later) that tells you whether an email is phishing and shows why: a score for the text, the links and the sender, the checks that confirmed it, and the words that weighed most. It works in Gmail and Outlook on the web, and on files or text you drop or paste into its popup.

This wiki is for people who use PhishLens. Developers will find the architecture, the threat model and the operations guide in the [repository](https://github.com/AnzouK/PhishLens/tree/main/docs), and how to contribute in the [README](https://github.com/AnzouK/PhishLens#contributing).

## Start here

1. [Install PhishLens](Installation): from the [Chrome Web Store](https://chromewebstore.google.com/detail/phishlens/bdglgccdgjdccemlnfpjlocfonhgdomk), or from a zip
2. [Use it in Gmail](Using-PhishLens-in-Gmail) or [in Outlook](Using-PhishLens-in-Outlook)
3. [Read a verdict](Reading-a-verdict)

## Other pages

- [Scanning attachments and files](Scanning-attachments-and-files)
- [Settings](Settings)
- [FAQ and troubleshooting](FAQ-and-troubleshooting)
- [Privacy in short](Privacy-in-short)
- [Running your own server](Running-your-own-server)
- [Languages](Languages)

## Good to know

- PhishLens is a second opinion. A "safe" verdict does not make a link safe to click if something feels off: check with the sender another way. An orange **Probably safe, but check** means something in the details deserves a look.
- PhishLens is available in English, French, Portuguese, Spanish, German, Italian, Dutch and Hausa (gear icon, **Language**).
- PhishLens Cloud reads the wording of emails in 22 languages; the link and sender checks work in every language (see [Languages](Languages)).
- Found a wrong verdict? Mark it **Wrong** in the popup (Insights) and, if you can, [open an issue](https://github.com/AnzouK/PhishLens/issues) without pasting private content.
