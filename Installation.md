# Install PhishLens

PhishLens is not on the Chrome Web Store or addons.mozilla.org yet, so it is loaded by hand. It takes two minutes and works in Chrome, Edge, Brave and other Chromium browsers, and in Firefox 140 or later.

## Chrome, Edge, Brave

1. Open the [latest release](https://github.com/AnzouK/PhishLens/releases/latest), download `PhishLens-extension-<version>.zip` (for example `PhishLens-extension-2.2.0.zip`) and unzip it.
2. Go to `chrome://extensions` (`edge://extensions` in Edge).
3. Turn on **Developer mode**.
4. Click **Load unpacked** and select the unzipped folder.
5. Pin PhishLens: click the puzzle icon in the toolbar, then the pin next to PhishLens.
6. Open or reload your Gmail or Outlook tab. A **Scan with PhishLens** button appears next to the subject of an open email.

## Firefox

1. From the same release, download `PhishLens-firefox-<version>.zip`.
2. Go to `about:debugging`, then **This Firefox**.
3. Click **Load Temporary Add-on** and select the zip.
4. Open or reload your Gmail or Outlook tab.

Firefox removes a temporary add-on when it closes, so load it again after a restart.

No account and no setting are needed: PhishLens uses the hosted server, PhishLens Cloud, by default. Before your first scan, a short privacy notice explains what is sent; press **Got it**. See [Settings](Settings) to use your own server instead.

## Update to a new version

1. Download and unzip the new release.
2. In Chrome: replace the files of the old folder with the new ones, then click the reload arrow on the PhishLens card in `chrome://extensions`. In Firefox: load the new zip with **Load Temporary Add-on**.
3. Your open Gmail and Outlook tabs pick up the new version by themselves. If a button does not answer, reload the tab.

In Chrome, your scan history and settings are kept when you reload the extension, but removing it deletes them: export your history first (see [Settings](Settings)) if you want to keep it.

## Check the version

The version is shown at the bottom of the popup, for example `v2.2.0`.
