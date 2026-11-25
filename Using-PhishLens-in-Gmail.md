# Use PhishLens in Gmail

## Scan an email

1. Open the email.
2. Click **Scan with PhishLens**, next to the subject.
3. The verdict appears above the message: **This email looks safe**, **Probably safe, but check** or **This email looks like phishing**, with a score for the wording, the links and the sender, chips for what was checked, and **Why this verdict?** with the words that weighed most.

With PhishLens Cloud, a short privacy notice appears before your first scan; press **Got it**.

See [Read a verdict](Reading-a-verdict) for what each part means.

In a conversation, PhishLens scans the last expanded message, not the whole thread (chip **Latest message of N**).

## Scan attachments

When an email has attachments, a **Scan N attachments** button appears under the attachment strip. Each file gets its own card with a verdict. For archives (ZIP, RAR, 7z), the card names the files inside that are the problem under **Do not open**. Details in [Scanning attachments and files](Scanning-attachments-and-files).

## Full headers

With **Read full headers** on (default, see [Settings](Settings)), PhishLens reads the message through Gmail's "Show original", so the sender checks see every header (SPF, DKIM, DMARC, the servers it went through). The chip **Full headers checked** on the verdict tells you it worked. When Gmail does not serve it, PhishLens falls back to what is visible on the page.

## Automatic scanning (optional)

Turn on **Scan new emails automatically** in [Settings](Settings). Then:

- unread emails in the inbox list are scanned without a click;
- a small **Safe** or **Phishing?** pill appears on each scanned row (there is no orange pill: open the email and scan it for the details);
- a notification appears when one looks like phishing; it shows the sender only, and a click brings back the Gmail tab;
- a status message shows at the bottom left of Gmail while it works.

Results are remembered, so the same email is not sent twice; a thread is scanned again when a new reply arrives. With PhishLens Cloud, automatic scanning waits until you have read the privacy notice (open PhishLens from the toolbar).

## Tips

- If the button does not appear, reload the Gmail tab.
- PhishLens works with every Gmail account open in the browser (`/mail/u/0`, `/mail/u/1`, ...).
