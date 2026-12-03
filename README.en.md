# Safari Protection Setup Guide: Actual Recording

[中文](README.md) | **English**

Follow **8 key steps with 11 actual screenshots** from the recording made on December 3, 2026.

## View the guide

- Open [en.html](en.html) in a browser for the complete English guide, with red callouts, enlarged screenshots and print styles. Images are embedded for offline use.
- If GitHub Pages is configured to publish this branch, the English guide is available at [https://arise903.github.io/safari-extension-guide/en.html](https://arise903.github.io/safari-extension-guide/en.html).
- Use the language links at the top of either webpage to switch between Chinese and English.
- Read the illustrated steps below directly on GitHub.
- [screenshots/](screenshots/) contains the extracted frames. [steps.en.json](steps.en.json) contains English instructions, recording timestamps and highlight coordinates. [steps.json](steps.json) contains the Chinese version.
- [previous-guide.html](previous-guide.html) preserves the tutorial that existed when this branch was created.

## Setup overview

Enable Safari extensions → Allow website access → Update and save rules → Turn on protection → Reload in Safari.

The HTML guide overlays red callouts. The screenshots below retain the recorded switch positions and status values.

### 1. Open a webpage in Safari

Open any regular webpage in Safari. Find the page menu beside the address bar; in this recording, it is on the left of the bottom address bar. You do not need to visit the website shown in the recording.

> The menu position varies with your iOS version and address bar layout. Look for the page menu icon beside the address bar.

**Recording 00:21 · Tap the page menu on the left of the address bar**

<a href="screenshots/01-page-menu.jpg"><img src="screenshots/01-page-menu.jpg" width="260" alt="Tap the page menu on the left of the address bar"></a>

### 2. Open Manage Extensions

Tap Manage Extensions in the page menu. On some iOS versions, choose Extensions first, then Manage Extensions.

**Recording 00:23 · Tap Manage Extensions**

<a href="screenshots/02-manage-extensions.jpg"><img src="screenshots/02-manage-extensions.jpg" width="260" alt="Tap Manage Extensions"></a>

### 3. Enable both app extensions

Turn on Ad Blocker (the content blocker) and Ad Blocker Safari Companion (the companion extension). Then tap the blue checkmark in the upper-right corner. Look for this app’s red AD icon.

> The second switch is still gray in this screenshot, so it needs to be turned on. Extension names may vary by app version. Leave other apps’ switches as they are.

**Recording 00:27 · Turn on both switches, then tap the blue checkmark**

<a href="screenshots/03-enable-extensions.jpg"><img src="screenshots/03-enable-extensions.jpg" width="260" alt="Turn on both switches, then tap the blue checkmark"></a>

### 4. Allow access to the websites you want to protect

Back on the webpage, open the page menu again and tap Ad Blocker Safari Companion, shown with an orange warning icon. When the permission prompt appears, select Always Allow…, then choose the scope of access. Always Allow on This Website grants access to the current site; Always Allow on Every Website grants access to all sites.

> Choose the scope that suits your needs. With access limited to the current website, companion features are authorized only on that site. Allow for One Day grants temporary access.

**Recording 00:31 · Open the page menu again and tap the companion extension**

<a href="screenshots/04a-open-companion.jpg"><img src="screenshots/04a-open-companion.jpg" width="260" alt="Open the page menu again and tap the companion extension"></a>

**Recording 00:33 · Select Always Allow…**

<a href="screenshots/04-allow-access.jpg"><img src="screenshots/04-allow-access.jpg" width="260" alt="Select Always Allow…"></a>

**Recording 00:36 · Choose access for this website or all websites**

<a href="screenshots/05-access-scope.jpg"><img src="screenshots/05-access-scope.jpg" width="260" alt="Choose access for this website or all websites"></a>

### 5. Return to the app and update the rules

Tap Update Now on the home screen. Wait for the download, parsing and saving stages to finish before continuing.

> A completed download does not mean the entire update is finished. If Save to System is still in progress, keep waiting. Rule counts in the screenshots are examples from this recording, not fixed values.

**Recording 00:43.5 · Return to the app and tap Update Now**

<a href="screenshots/06-update-rules.jpg"><img src="screenshots/06-update-rules.jpg" width="260" alt="Return to the app and tap Update Now"></a>

**Recording 01:22.5 · Wait for downloading, parsing and saving to finish**

<a href="screenshots/07-wait-for-rules.jpg"><img src="screenshots/07-wait-for-rules.jpg" width="260" alt="Wait for downloading, parsing and saving to finish"></a>

### 6. Turn on protection in the app

Once the rule update finishes, return to the Protect tab. Tap the red power button on the right and wait for the status to change.

> Both the Safari extensions and the protection switch inside the app need to be enabled. Avoid tapping the button repeatedly while the status is changing.

**Recording 01:25.5 · Tap the red power button to turn on protection**

<a href="screenshots/08-turn-on-protection.jpg"><img src="screenshots/08-turn-on-protection.jpg" width="260" alt="Tap the red power button to turn on protection"></a>

### 7. Confirm that protection is active

A green shield and the message Safari filtering is active indicate that protection is active in the app.

> If protection is still off, check both Safari extension switches and confirm that the rule update has finished. Return to the app and check again. An unknown status does not necessarily mean an extension is disabled.

**Recording 01:28.5 · Look for the green shield and Safari filtering is active**

<a href="screenshots/09-protection-ready.jpg"><img src="screenshots/09-protection-ready.jpg" width="260" alt="Look for the green shield and Safari filtering is active"></a>

### 8. Return to Safari and reload the page

Return to your Safari webpage and tap the reload button in the address bar. You can now continue browsing; this app does not need to stay in the foreground.

> The recording shows this webpage after reloading. Filtering results vary by website. This guide does not imply that ads inside other apps will also be blocked.

**Recording 01:44 · Return to Safari and reload the webpage**

<a href="screenshots/10-refresh-safari.jpg"><img src="screenshots/10-refresh-safari.jpg" width="260" alt="Return to Safari and reload the webpage"></a>

## Final checks

- This app’s extensions are enabled in Safari.
- Rule downloading, parsing and saving have all finished.
- The app shows protection is active. Return to Safari and reload the page.

## Recording and screenshots

Source: the user-provided `ScreenRecording_12-03-2026 16-10-09_1.MP4`, about 1 minute 46 seconds long. Only key screenshots and step data are included; the full recording is not uploaded. Screenshots were proportionally resized to 708 pixels wide and JPEG-compressed. Switches and status values have not been changed. You can use any regular webpage to follow this guide; visiting the example website is not required.

This update is on the dedicated guide branch. It does not merge into `main` or change the GitHub Pages deployment settings.
