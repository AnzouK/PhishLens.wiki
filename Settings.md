# Settings

Open the popup and click the gear icon.

## Backend: where emails are analysed

| Option | What it means |
| --- | --- |
| **PhishLens Cloud** (default) | The hosted server at `anzouk.duckdns.org`, over HTTPS. Nothing to install. Emails are analysed in memory and not stored (see [Privacy in short](Privacy-in-short)). |
| **Local backend (Docker)** | Your own server on this computer, `http://127.0.0.1:8000`. Emails never leave your machine. See [Running your own server](Running-your-own-server). |
| **Custom URL** | Your own server elsewhere. Use an `https://` address: with `http://` to a remote machine, emails would cross the internet unencrypted, and the settings warn you. |

**Test connection** checks that the chosen server answers.

## Gmail options

- **Read full headers** (on by default): uses Gmail's "Show original" so the sender checks see every header.
- **Scan new emails automatically** (off by default): scans unread emails in the inbox list without a click and notifies you when one looks like phishing.

## Theme

The half-circle icon switches between dark and light.

## Insights: history and reviews

The chart icon opens **Insights**:

- the list of your recent scans (subject, sender, verdict, scores), kept in your browser only;
- **Right / Wrong** on each scan, to record whether the verdict was correct;
- charts of your scans over time;
- **Export** as CSV or JSON, and **Clear** to delete the history.

Export your history before removing the extension: removing it deletes everything it stored.
