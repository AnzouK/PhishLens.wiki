# Read a verdict

## The headline

| Headline | Colour | What it means |
| --- | --- | --- |
| **This email looks safe** | Green | Nothing points to phishing. |
| **Probably safe, but check** | Orange | The verdict is safe, but something in the details is unusual. Look at them before you click or reply. |
| **This email looks like phishing** | Red | Do not click the links, do not open the attachments, do not reply with information. Check with the sender through another channel you already know. |

**Probably safe, but check** appears when the verdict is safe but one of the scores is at 70% or more (a red meter), or when there is an orange or red sign: a forwarded email, a shared file or form, a failed sender check, a link flagged by a threat-intelligence list, a sender using a brand name from an unrelated address, a sender on the Spamhaus list, or a warning sign on a file. The line under the headline always says why (for example "forwarded email", "shared file", or a trusted or DKIM-proven sender next to a high score), and the matching chip is shown. PhishLens does not change the server's verdict or scores: it only shows them with more caution.

For files, the headlines are **This file looks safe**, **Probably safe, but check** (the line says to look at the details "before you open it") and **This file looks like phishing**. On the attachment cards in Gmail they are shorter: **Looks safe**, **Probably safe, but check**, **Looks like phishing**.

**Could not look inside this file** (**Could not look inside** on the attachment cards) is the orange state for a file PhishLens could not read: password-protected, a disk image or an archive it cannot open. Attackers use this to get past scanners. Open it only if you expected it.

## The three scores

| Score | What it looks at |
| --- | --- |
| **Message content** (Wording) | The text, read by a language model trained on phishing and normal emails. |
| **Links in the email** (Links) | The addresses the links really point to (not the text you see), checked against threat-intelligence lists and link rules. |
| **Sender & headers** (Sender) | Whether the sender is who it claims to be: SPF, DKIM and DMARC (in Gmail), reply-to tricks, a brand name sent from an unrelated address. |

The meters turn orange from 40% and red from 70%. A high score is a warning sign, not a verdict on its own: PhishLens combines the three with the evidence below. A score shows **not checked** when there was nothing to read (almost no text, or no sender information for pasted text).

## Evidence chips

Chips are sorted worst first (red, then orange, then green).

- **Flagged by Google Safe Browsing**: a link is on Google's list of dangerous sites. This alone makes the verdict "phishing", whoever the sender is.
- **Flagged by** PhishTank, URLhaus or Spamhaus: a link is on one of these lists. It raises the links score; on a safe verdict it shows **Probably safe, but check**.
- **Links checked, none flagged**: every link was checked and no list knows it.
- **DKIM verified / Delivered by Gmail / Trusted sender / Internal sender**: the sender's identity was confirmed. The wording score then weighs less, because real banks and universities also write "verify your account".
- **DMARC fail, DKIM fail, SPF fail**: the email claims a sender it could not prove. SPF failing while DMARC passes is usual for mailing lists and forwarding, so it is not shown as a warning.
- **Uses the name ..., sent from ...**: the sender shows a brand name, but the address belongs to another domain.
- **Sender on Spamhaus list**: the sender's domain is on the Spamhaus block list.
- **Forwarded**: the trust of the person who forwarded it is not applied to the forwarded content.
- **Shared file**: the email points to a shared document or form (Google Drive, OneDrive, Dropbox...), a common phishing trick. Open it only if you expected it, and never sign in from it.

## Why this verdict?

Click it to see the words that weighed most in the wording score: red words point to phishing, green words to safe, and a stronger colour means a stronger effect.

## Language and "Wrong verdict?"

Under the verdict, PhishLens says which language it detected. Click
**Correct**, or **Not this language** and pick the right one: the answer
stays in your history and helps improve detection if you share your
statistics.

**Wrong verdict? Report it** opens the text that would be sent, with
names, your own name and address, email addresses, phone numbers, long
numbers and the paths of links already removed. Delete anything else you
want, tick the box and press **Send**: it goes to PhishLens Cloud with
the verdict and the scores, nothing else. You get a reference; quote it
if you want the report deleted. See
[Privacy in short](Privacy-in-short).

## Known limits

- The wording score is less proven in languages the model was not tested on, and technical documents full of security words (passwords, accounts, credentials) can be over-scored (see [Languages](Languages)).
- A brand-new phishing site that no list knows yet can pass the link checks.
- PhishLens does not open links or run attachments: it reads them.

If a verdict is wrong, mark it **Wrong** in the popup's Insights view. It helps measure PhishLens on real mail.
