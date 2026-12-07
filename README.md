# Read & Translate Privacy Policy

**Effective date: December 7, 2026**

This Privacy Policy explains how the **Read & Translate** Android application (the “App”) handles information when you read books, translate text, use text-to-speech, look up words, and generate illustrations.

## 1. Who is responsible for the App

Developer: **Roman-Sokolov-V**.

For privacy questions, use the developer contact details shown on the App’s Google Play listing. Do not send API keys, full book texts, or other confidential information.

## 2. Accounts and information collected by the developer

The App does not create user accounts and does not have a developer-operated server to which the developer sends your library, vocabulary, or settings. The App does not include developer-operated analytics. As of the date of this version, no advertising SDK has been integrated and no ads are being shown. Google AdMob is planned for a future release; once enabled, the Google Mobile Ads SDK will process data as described in Section 4.

The App has Internet access for the online services you choose to use. It does not request Android permissions to access contacts, location, the camera, or the microphone. You choose a book file through Android’s system file picker; the App receives access to the selected file, not to all files on your device.

## 3. Information stored on your device

To provide its features, the App may store in its private device storage:

- the Android reference to a selected file, its name and book metadata, parsed book text and its cache, your reading position, and the time the book was last opened;
- translations needed for the current reading session, and generated illustrations and audio cached for reuse;
- words you add to your vocabulary, their translations, quiz statistics, and vocabulary settings;
- language, display, and other settings, as well as book-source addresses you add;
- API keys or credentials for third-party services, if you add or connect them.

API keys are stored separately from ordinary settings in encrypted storage using Android Keystore. The key vault is located in a directory excluded from Android Auto Backup. Other App files are stored in the App’s private storage.

Android backup may include other App data or restore it to a device, depending on the Android version, device backup settings, and Google account. The App does not control backups created by Android or the device manufacturer.

## 4. Sharing information with third-party services

Reading a book or adding it to your library does not send its text to the developer. However, when you start an online feature, the information needed for that feature is sent to the provider you selected. Do not submit confidential excerpts, personal information, or material you are not authorized to share through these features.

Depending on the feature and selected service, the following information may be sent:

| Feature | Information that may be sent | Services |
|---|---|---|
| Cloud translation of an excerpt | Excerpt text, translation languages, and, where applicable, context | Google Gemini API, Huawei ML Kit Cloud, or Pollinations |
| Looking up or translating an individual word | The selected word and information needed to provide a translation, transcription, or synonyms | Google ML Kit, Google Gemini API, Huawei ML Kit, or Pollinations, depending on the selected method |
| Generating an illustration | Excerpt text or a generated prompt; depending on your settings, book title, author, chapter, style, additional context, or previous excerpts | Google Gemini API or Pollinations |
| Cloud text-to-speech | Excerpt or word text and language code | Google Gemini API for Gemini TTS |
| Connecting Pollinations BYOP | Authorization request data and the token needed to connect a Pollinations account | Pollinations |
| Downloading language models | A request to download the selected model | Google Play services/Google ML Kit or Huawei Mobile Services/Huawei ML Kit |
| Advertising (after it is enabled in a future release) | IP address, product interactions, diagnostic information, and device/account identifiers, including the Android advertising ID and App Set ID where available | Google AdMob (Google Mobile Ads SDK) |

Google ML Kit translates text locally on your device after language models have been downloaded. Huawei ML Kit can translate locally if you select its local mode; in cloud mode, Huawei processes the text. Processing by Android system Text-to-Speech depends on the engine and Android settings: some engines work on-device, while others may use network services.

When Google AdMob is enabled, its SDK will automatically collect and share the data listed above with Google for advertising, ad measurement, analytics, and fraud prevention. The IP address may be used to estimate a device’s general location; the App does not provide the SDK with precise location. Ad personalization depends on available settings, user consent where required, and Google’s policies. Google processes this information under its own policies. You can reset or delete the Android advertising ID in Android settings. For details, see [How Google uses information in advertising](https://policies.google.com/technologies/ads) and [Data processed by the Google Mobile Ads SDK](https://developers.google.com/admob/android/privacy/play-data-disclosure).

To operate online services, a provider may receive technical request information such as your IP address, request time, app or device information, and an identifier or API key used for authorization. Your network operator may see connection information such as the server IP address and connection time; HTTPS encrypts request contents. The App’s developer does not receive this information through a developer-operated server.

Third-party providers process requests under their own policies, terms, and account settings. They may process information outside your country. Review their documents before using their services:

- [Google Privacy Policy](https://policies.google.com/privacy)
- [Gemini API Additional Terms of Service](https://ai.google.dev/gemini-api/terms)
- [Huawei Privacy Policy](https://www.huawei.com/en/privacy-policy)
- [Pollinations Privacy Policy](https://pollinations.ai/privacy)

For the Gemini API, Google’s use of prompts and responses depends, among other things, on whether you use a paid or unpaid service tier. Under the Gemini API terms, Google may use data submitted to unpaid services and generated responses to improve and develop products and technologies; human reviewers may process them. Do not submit confidential, sensitive, or personal information through the unpaid Gemini API services. Check Google’s current terms for your account and service tier.

The Gemini API terms also require users of the service to be at least 18 years old and restrict its use in applications directed to or likely to be accessed by people under 18. The App does not verify users’ ages. Do not use Gemini features if you are under 18. This statement alone does not enforce age restrictions; the App’s compliance with Google’s current terms must be verified separately before Gemini features are distributed.

If you open a book source, the App opens its address in an external browser. The visited website and browser may receive technical information and process it under their own policies. Book-source addresses you add are stored locally.

## 5. Diagnostic logs

The App may write technical error messages to the Android system log. Some illustration-generation messages may include the generated prompt, which can contain part of a book’s text and context you entered. The App does not send these logs to a developer-operated server, but they may be included in an error report if you or the system separately submits one. Review diagnostic reports before sharing them.

## 6. Purposes and sale of information

Local information is used to provide reading, reading progress, vocabulary, settings, and caching features. Information sent to a third-party service is used to perform the feature you started, under that service’s policies.

The developer does not sell information processed through the App. The App does not send book or vocabulary content to the developer for advertising or profiling. If Google AdMob is enabled, advertising data will be shared with Google for the advertising purposes described above; this does not mean that the developer sells book or vocabulary content. Third-party providers’ processing is also governed by their own terms.

## 7. Retention and deletion

Local information remains in the App’s storage until you delete it, Android removes it, or you clear the App’s data or uninstall the App. To clear local data, use Android’s **Settings → Apps → Read & Translate → Storage → Clear data** option or uninstall the App. An Android backup may later restore some data.

Removing a book entry from the library removes the entry but does not guarantee deletion of all related local caches. You can remove API keys in the settings for the relevant service, individual words from your vocabulary, and custom sources from the source list.

The developer does not store copies of books, vocabulary, or requests on a developer-operated server, so there is no App server data for the developer to delete upon request. Retention periods for requests, results, and technical logs held by third-party providers are governed by those providers’ policies and settings. Contact the relevant provider or manage its account settings to request deletion of information it holds.

After AdMob is enabled in a future release, you can reset or delete the Android advertising ID in Android settings. Deletion of information already received by Google is governed by Google’s account settings and procedures.

## 8. Security

The App’s network requests to the listed online services use HTTPS. API keys you add are encrypted using Android Keystore. Other local information is stored in the App’s private storage and protected by Android’s security mechanisms. No method of transmission or storage can guarantee absolute security.

## 9. Children

The App does not verify age or parental consent. Because of Gemini API restrictions, Gemini features are not intended for users under 18. Do not submit children’s personal information to external AI services through the App.

## 10. Changes to this Policy

This Policy may be updated when the App’s features, data practices, or applicable legal requirements change. The current version will be published where this document is hosted; its effective date appears at the beginning.
