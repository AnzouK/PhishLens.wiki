# Settings

Open the popup and click the gear icon.

## Language

Pick the language of the interface, or **Automatic (browser language)** to follow your browser. See [Languages](Languages).

## Server: where emails are analysed

| Option | What it means |
| --- | --- |
| **PhishLens Cloud** (default) | The hosted server at `phishlens.dev`, over HTTPS. Nothing to install. Emails are analysed in memory and not stored (see [Privacy in short](Privacy-in-short)). |
| **Local backend (Docker)** | Your own server on this computer, `http://127.0.0.1:8000`. Emails never leave your machine. The browser asks once for permission to reach `127.0.0.1` and `localhost`. See [Running your own server](Running-your-own-server). |
| **Custom URL** | Your own server elsewhere. The address is saved when you press Enter or leave the field, and the browser asks for permission to reach that host alone. Use an `https://` address: with `http://` to a server outside your network, emails would cross the internet unencrypted, and the settings ask you to confirm. |

**Test connection** checks that the chosen server answers, and shows its version and the text model it runs, for example `Connected · server 2.2.0 · text model: ...`. A server running the English model gets a warning that it raises many more false alarms than PhishLens Cloud. An older server answers `Connected · older server that does not report its version`: it works, it just does not say which version it is.

## Gmail options

- **Read full headers** (on by default): uses Gmail's "Show original" so the sender checks see every header.
- **Scan new emails automatically** (off by default): scans unread emails in the inbox list without a click and notifies you when one looks like phishing (the notification shows the sender only).

## Theme

The half-circle icon switches between dark and light.

## Insights: history and reviews

The chart icon opens **Insights**:

- your total scans, the share flagged as phishing, a chart of the last 30 days and the top phishing words;
- **Live accuracy (your reviews)**, computed from the scans you marked;
- **Recent scans** (subject, sender, verdict, scores), kept in your browser only, with **Right / Wrong** on each to record whether the verdict was correct;
- **CSV** and **JSON** to download the history, and **Clear** to delete it;
- **Report** on a scan you marked **Wrong**: sends that email, redacted, for review (the redacted text of Gmail and Outlook scans is kept 7 days; for older or other scans you paste the text yourself);
- **Share my statistics**: sends your history without subject, sender or text (day, source, verdict, scores, your review, the language), after showing every row it sends.

Export your history before removing the extension: removing it deletes everything it stored.

## About

At the bottom of the settings: a link to the source code, and the credits for the threat-intelligence services, models and training data PhishLens relies on, with a link to [all credits and licenses](https://github.com/AnzouK/PhishLens#credits).
