# Languages

## The interface

PhishLens speaks **English, French, Portuguese, Spanish, German, Italian, Dutch and Hausa**: the popup, the banners in Gmail and Outlook, the attachment results and the notifications.

By default it follows your browser's language (English if your browser uses another language). To choose one:

1. Open the popup and click the gear icon.
2. Under **Language**, pick a language, or **Automatic** to follow the browser again.

The change applies at once, including in Gmail and Outlook tabs that are already open.

The Hausa translation is new and waiting for review by a native speaker. If a word reads wrong, please [open an issue](https://github.com/AnzouK/PhishLens/issues) with the text you saw and a better wording.

## The website

[phishlens.dev](https://phishlens.dev) is available in the same eight languages: use the language menu in the header of any page. On an English page, when your browser uses another of these languages, a bar offers the page in it; close it or pick a language and it does not come back. The privacy policy and the terms are translated too; the English version is the reference if the two ever differ.

## Emails in other languages

| Check | Works in any language? |
| --- | --- |
| Links (threat-intelligence lists, link model) | Yes |
| Sender (SPF, DKIM, DMARC) | Yes |
| Attachments: macros, archives, QR codes, file types | Yes |
| Text read from images and scanned PDFs (OCR) | Most languages written in Latin, Cyrillic, Arabic, Chinese, Japanese, Korean or Devanagari script |
| Wording score | 22 languages on PhishLens Cloud; tested on real phishing in English, French, German, Dutch, Portuguese and Spanish |

Since version 2.0, PhishLens Cloud reads the wording with a multilingual model trained on 22 languages. It has been checked on real phishing in English, French, German, Dutch, Portuguese and Spanish; in the other languages (Hausa or Yoruba, for example) its score is less proven, so give more weight to the links and sender checks there, and to your own judgement. Under each verdict, PhishLens shows the language it detected: confirm it or correct it, it helps measure how well each language is read. A server you run yourself uses the public English model, which raises more false alarms, especially outside English: the multilingual model is private because part of its training mail is (see [Running your own server](Running-your-own-server)).
