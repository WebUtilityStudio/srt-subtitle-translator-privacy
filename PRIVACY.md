# Privacy Policy for SRT Subtitle Translator

**Effective Date:** December 6, 2026  

> **Summary:** SRT Subtitle Translator does **not** operate any developer backend server, does **not** require account registration, and does **not** collect, store, track, or sell your personal data, subtitle files, API keys, or browsing history.

---

## 1. Overview & Zero-Backend Architecture

SRT Subtitle Translator is a Manifest V3 Chrome Side Panel extension packaged with zero external CDNs, analytics scripts, or telemetry trackers. **Files are opened on your device. On-device translation runs locally when supported. Cloud translation sends subtitle text to the provider you choose.** All subtitle parsing (`.srt`, `.vtt`, `.ass`, `.ssa`), cue editing, timing synchronization, and file exports run directly inside your browser.

## 2. Information We Do Not Collect

- No account credentials, names, email addresses, or user profiles.
- No browsing history, visited URLs, or background tab activity.
- No copies of your uploaded subtitle files, video captions, or translated outputs on developer-controlled servers.
- No advertising identifiers, cookies, fingerprinting, or third-party analytics.

## 3. How Subtitle Translation Works

You control which translation engine processes the subtitle lines you explicitly choose to translate:

- **Standard (Smart Auto) Mode:** On supported devices and language pairs, SRT Subtitle Translator prioritizes Chrome's built-in On-Device AI (`Translator` / `LanguageDetector` APIs), translating subtitle text locally on your computer. When On-Device AI is unavailable, the Side Panel indicates Fast Cloud mode and sends only the subtitle text segments you submit directly from your browser to public translation endpoints (`translate.googleapis.com` or fallback `api.mymemory.translated.net`) to return the translated text. Subtitle files are never saved on any developer server.
- **Studio Quality (Custom API Key) Mode:** If you enter your own API key for OpenAI, Groq, Google Gemini, or DeepL, your key is stored strictly locally in `chrome.storage.local` on your device. Translation requests are sent directly from your browser over HTTPS to the provider endpoint you selected. We never see, proxy, or log your API keys or prompts.

## 4. Local Storage & Settings

Your preferences—such as UI theme (light or dark), selected source and target languages, translation mode, bilingual line order, optional Pro license status (verified directly with LemonSqueezy if enabled), and local usage counters—are stored exclusively inside your browser via `chrome.storage.local`. You can clear this data at any time by removing the extension or clearing extension storage in Chrome.

## 5. Active Tab Caption Extraction & Permissions

Caption scanning only runs when you explicitly switch to or trigger **Video Captions** in the Side Panel on the active tab. Using `activeTab`, `scripting`, and scoped access to `https://www.youtube.com/*`, the extension reads only caption track metadata or player subtitle tracks from the currently active video page—never from background tabs or unrelated websites.

## 6. Chrome Web Store Limited Use Compliance

The use of information received from Google APIs and browser permissions by SRT Subtitle Translator strictly adheres to the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/limited-use/), including the Limited Use requirements. Data accessed in the active tab is used solely to provide user-requested subtitle extraction, translation, editing, and export features, and is never transferred to third parties for advertising, data brokering, or model training by the developer.

## 7. Optional Support & Feedback

If you choose to submit a question, bug report, or feature request via our [Help & Support page](https://webutilitystudio.github.io/srt-subtitle-translator-privacy/support.html), participation is completely voluntary and does not collect personal data or email addresses automatically.

## 8. Changes to This Policy

We may update this Privacy Policy as the extension evolves. Any updates will be reflected by updating the Effective Date at the top of this document.

## 9. Contact

If you have questions about this Privacy Policy or data handling in SRT Subtitle Translator, please reach out via our [Help & Support page](https://webutilitystudio.github.io/srt-subtitle-translator-privacy/support.html) or via the Chrome Web Store support tab for this extension.
