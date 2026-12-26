# Privacy Policy — Boriya (보리야)
**Effective date:** December 21, 2026  
**Last updated:** December 26, 2026

**Boriya** ("the app", "we", "us") is an independent Android app that connects to compatible Bluetooth smart glasses and uses AI services that you configure yourself to provide live interpretation, live captions, and photo Q&A. The app is not affiliated with, endorsed by, or sponsored by the manufacturer of any smart glasses it is compatible with.

This policy explains what the app accesses, where your data goes, and what stays on your device.

### 1. In short
We do not run a server and we do not have an account system. We do not receive or store your audio, photos, conversations, or API keys. The app works on a **bring-your-own-key (BYOK)** model. Your API keys are stored only on your device. To do its job, the app sends your audio, photos, and text directly from your device to the AI providers whose keys you enter (for example Google Gemini, Groq, Google Cloud TTS), under your own account with them. Everything else — settings, recent questions, saved facts, the paired glasses address — stays on your device and is removed when you clear app data or uninstall the app.

### 2. Permissions and how they are used
* **Microphone (`RECORD_AUDIO`)** — to hear your speech for speech-to-text, live interpretation, voice questions, and stop commands. Audio is captured only while a feature that listens is active.
* **Bluetooth (`BLUETOOTH_SCAN`, `BLUETOOTH_CONNECT`, `BLUETOOTH_ADMIN` on older Android versions)** — to find, pair with, connect to, and exchange data with your glasses, and to route audio to them.
* **Camera (`CAMERA`) and photos (`READ_MEDIA_IMAGES` / photo picker)** — only when you take or choose a photo for vision Q&A and image translation.
* **Location (`ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`) — optional.** Used to show weather for your current area when you allow it. On Android 11 and lower, the system may also require location permission for Bluetooth scanning. The app does not keep a location history.
* **Notifications (`POST_NOTIFICATIONS`)** — to show ongoing status while interpretation is running.
* **Battery optimization exemption (optional)** — to keep listening while the screen is off.

### 3. On-device processing
Some speech recognition runs on your phone using speech models you download in the app. For those functions, audio is processed on the device and is not sent anywhere.

### 4. Third-party AI services you configure
When you use interpretation, live captions, vision Q&A, or spoken answers, the app sends the relevant audio, photo, or text directly from your device to the provider you configured. These currently include:
* **Google (Gemini API, Google Cloud TTS)** — https://google.com
* **Groq (Groq API)** — https://groq.com
* Any other provider whose key you enter

We do not operate these services and do not control them. How they process and retain data is governed by their own terms and privacy policies, which we encourage you to review. We do not sell or rent your personal data.

### 5. Contact
If you have any questions about this Privacy Policy, please contact us via the developer email listed on the Google Play Store listing for **Boriya**.

9. Contact
Questions about this policy or the app's data practices:

Email: aa112345@naver.com
