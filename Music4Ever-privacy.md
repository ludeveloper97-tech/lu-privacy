# Music4Ever Privacy Policy

**Last updated: November 29, 2026**

## 1. Who is responsible and what this policy covers

**LuDev** is responsible for Music4Ever and the data processing described in this policy. For privacy questions or to exercise your rights, contact **[ludeveloper97@gmail.com](mailto:ludeveloper97@gmail.com)**.

This policy applies exclusively to **Music4Ever for Android distributed through Google Play**, package `com.ludev.musicforever`. It explains the information the app uses to work with links, play content, capture authorized audio, and save files.

Individual features work without creating a Music4Ever account. Google Play handles purchases with your store account. Accounts you use with music services belong to those services.

## 2. Information the app uses

| Information | Purpose | Where it is processed |
| --- | --- | --- |
| Links and text you paste or share with Music4Ever | Identify content, import playlists, and prepare searches or downloads | On your device and, when content is requested, by the source service |
| Title, artist, album, artwork, identifier, duration, and playback status | Display the song, organize the queue, control capture, and add file metadata | Mainly on your device; metadata and images may be requested from external services |
| Captured audio and downloaded audio or video | Produce the file and convert it to your chosen format | Capture, conversion, and saving take place on your device; downloads receive content from the provider |
| Language, formats, quality, selected service, and chosen folder | Remember your preferences and save files where you choose | Local app storage |
| Queue entries, results, errors, and technical task information | Show progress, restore results, and diagnose problems | App memory and local storage, depending on the feature |
| Cookies and other embedded browser data | Maintain sessions and allow service websites to work | The local browser profile and the relevant web services |
| Information you send us by email | Answer questions and privacy requests | LuDev's support mailbox and email provider |

Links, titles, and searches may reveal your content preferences. We do not use them to build advertising profiles.

## 3. Local processing and Internet connections

Music4Ever captures audio, converts formats, and saves files on your device. **It does not automatically send your recordings, saved files, queue, or local reports to a LuDev server.** We do not keep a cloud library of your files and cannot remotely access files stored only on your device.

Connected features do require external communications. When you look up a link, retrieve artwork, search for a song, sign in, play content, or download it, your device connects to the relevant service and its content delivery or authentication providers. These recipients receive the request, your IP address, and technical connection details such as the browser or client identifier, which may include operating system or device information. If you are signed in, the service may associate that activity with your account.

When you share a Shazam link, the app looks up the song information on Shazam. If you then use a search in another service, the necessary terms, such as the title and artist, are sent to that destination. Music4Ever does not need to record your microphone to interpret a shared Shazam link.

### Advertising during downloads and playback

In the free **Google Play** edition, Music4Ever reserves space for one Google AdMob banner at the bottom of the downloads screen. You can start a download and open the finished file without tapping an ad or watching a video. The app requests non-personalized ads. Recordings, searches, links, track titles, and queue contents are excluded from ad requests.

When you tap **Download** or **Record**, the free Play edition may also offer a full-screen ad that it loads in advance. You can choose **View ad** or **Continue without ad**. If you view the ad, the task starts when you close it. The app remembers on your device when it last offered an ad to space out these invitations.

In the library, the free Play edition may also show a full-screen ad between songs after at least 15 minutes of actual playback. It only appears while the app is visible and the device is unlocked, never in the middle of a song. Playback continues when the ad is closed; if no ad is available, the queue continues without waiting. Pauses do not count, and seeking forward does not increase the counter. Listening time is calculated locally in memory and is not sent to Google. Download and playback ads share frequency limits to prevent consecutive interruptions. Premium also removes these ads.

To serve and measure ads, diagnose problems, and prevent fraud, Google’s SDK may transmit your IP address, identifiers such as the Android advertising ID, ad interactions, and performance data. The IP address can be used to estimate your general location. You can manage your advertising ID in Android’s privacy settings. [Google’s SDK data disclosure](https://developers.google.com/admob/android/privacy/play-data-disclosure).

Before requesting an ad, Music4Ever checks Google’s consent platform. A form appears when required. The app requests ads only when the platform indicates it can do so. When Google makes the option available, you can revisit your choice in **Settings → Ad privacy choices**.

Activating **Premium** removes Music4Ever ads. Music services you open in the embedded player manage their own advertising.

### Purchases and restoration

Purchases are processed through **Google Play**. LuDev’s server uses Firebase Authentication, Cloud Functions, and Firestore to verify and restore access, using an anonymous identifier, app package, product ID, and Google purchase token. It may retain a token hash, order identifier, and entitlement status. LuDev does not receive your full card number. Purchase records are kept as needed to restore access, process refunds, and meet applicable obligations. For access or deletion requests, contact ludeveloper97@gmail.com. [Google privacy](https://policies.google.com/privacy) · [Firebase privacy](https://firebase.google.com/support/privacy).

## 4. Android permissions

We request the permissions needed for the feature you choose:

- **Audio permission and system capture authorization:** these allow the app to capture playback audio from the selected source. Android may display a microphone permission and a screen-sharing or screen-capture prompt. In this workflow, Music4Ever captures playback audio; it does not record the microphone, screenshots, or screen video. You must authorize the session through the system dialog.
- **Notification access, when an integration needs it:** this allows access to compatible players' media sessions and controls. Music4Ever does not use this access to read your messages or store other apps' notifications.
- **Posting notifications:** this allows progress and completion notices. You can disable them in Android settings; the system may still display its own indicators for active tasks.
- **Access to selected files or folders:** access is granted through Android's document picker. The app remembers permission for your chosen folder so it can save future tasks there; it does not request general access to all your files.
- **Internet access, foreground services, and keeping tasks running:** these allow the app to reach content sources and continue tasks you started while the app is not on screen.

You can stop a task using the app or system controls and revoke permissions in Android settings. Denying or revoking a permission may prevent the feature that requires it from working. The app does not request access to your contacts, SMS messages, camera, or GPS location.

## 5. Embedded browser and external services

The integrated player uses **Mozilla GeckoView**. Websites may store cookies, web storage, and session data. You enter credentials on the provider's page; Music4Ever does not create its own password database or send those credentials to LuDev. Closing the player screen does not sign you out or delete its data.

The browser engine may make technical connections to its providers' services for operation and security. The technical information they receive depends on the engine configuration and the connection. Music4Ever's policy does not replace the terms of the websites you visit.

Services you may use include Spotify, YouTube, Shazam, Apple Music, and supported video sites such as Vimeo, Dailymotion, TikTok, and Twitch. Feature availability depends on the service and app version. Examples of relevant policies include [Spotify](https://www.spotify.com/legal/privacy-policy/), [Google and YouTube](https://policies.google.com/privacy), [Apple and Shazam](https://www.apple.com/legal/privacy/), and [Mozilla's privacy information](https://www.mozilla.org/privacy/). For other sites, consult the policy on that website.

If you choose a folder managed by a cloud storage provider, that provider may receive or synchronize the files. When you tap **Open**, the selected player or app is granted access to the relevant file. Those apps process data under their own policies.

After several saves, Music4Ever may invite you to review the app on Google Play. It keeps a counter and the date of the last request on your device to limit these prompts. The request does not send Google information about your songs or saved files. If you submit a rating or comment, Google Play manages it through your account; you can edit or delete it in the store. The app does not receive your response to the prompt.

### Song lyrics

When displaying a song in the player, Music4Ever may query **LRCLIB** for its lyrics. The request sends the title, artist, album (if available) and known duration, along with the Music4Ever application name and version. As with any connection to that service, LRCLIB receives the connection's IP address. We do not send the audio, its local path or your entire library. Lookups are made per song, with a local cache to reduce requests.

Retrieved lyrics are stored in the app's private storage and can be used offline. Updates are checked after 30 days; lookups with no result are checked again after one day. Lyrics imported from an LRC file take priority, are copied into private storage and are not sent to LRCLIB. The music file is not modified. These copies remain until you clear Music4Ever's storage or uninstall the app; this does not remove your original LRC files. Provider information: [LRCLIB](https://lrclib.net/).

## 6. Recipients and use of information

**LuDev does not sell your personal information or use it for personalized advertising.** Google receives the advertising data described in section 3 when AdMob is used. Google Play and the verification services described in section 3 receive the information needed to process or restore purchases.

If you email us, we receive your email address, message, and any attachments. We use Gmail for our contact mailbox, so Google is involved in processing that correspondence. Do not send passwords, cookies, session tokens, or private files that are unnecessary to resolve your question.

We may disclose information we actually hold when necessary to comply with a legal obligation or a valid request from an authority. This does not give us access to files that remain only on your device.

## 7. Retention and deletion

- **Exported files:** these remain in your chosen location until you delete them. Uninstalling Music4Ever or clearing the queue does not delete them. You can remove them through your file manager or the relevant storage provider.
- **Internal captures and local results:** these may remain in app storage so a capture can be restored, reviewed, or exported again. They are not guaranteed to be automatically deleted after you save a copy. To remove the app's private data, use Android's option to clear its storage or uninstall it.
- **Queue:** you can remove entries or clear the queue in the app. This removes queue entries, not audio or video files already created, and does not necessarily remove internal capture originals.
- **Preferences and folder permissions:** these are retained for later use. You can change the folder in Settings; clearing app storage removes the app's local preferences.
- **Working files and cache:** temporary web download files are removed when each task closes normally. An interruption may leave cached files, which you can remove through Android settings.
- **Browser data:** this may remain until the website expires it or you delete it by clearing Music4Ever's storage. Signing out of a provider does not necessarily remove all cached data. Clearing Music4Ever's data does not delete your external account or the provider's records.
- **Support requests:** we retain correspondence for as long as needed to resolve and follow up on the request, handle privacy rights requests, and meet applicable legal obligations. You can request deletion by email. If we must keep any information, we will explain why and the retention criteria.

Android and device manufacturers' backup or device-transfer features may include certain data depending on your settings. Music4Ever does not offer its own synchronization service. Manage external backups with the relevant provider as well; they may restore previously stored data.

## 8. Security and international processing

The app uses Android's private storage for internal data and system permissions to access documents. Supported link integrations accept HTTPS addresses. The security and subsequent handling of information by external services also depend on those providers. We do not promise end-to-end encryption or additional encryption of exported files.

Content, authentication, browser, email, or storage providers may process information in countries other than yours. Their policies explain where processing takes place and the safeguards they apply. LuDev does not transfer your local library to a server of its own.

## 9. Your rights

Where data protection law applies, we process data as necessary to provide requested features, answer inquiries based on our legitimate interest, and meet legal obligations. We will request consent where required.

You may request access, correction, deletion, restriction, or portability of your data, and object to processing where applicable, by emailing **ludeveloper97@gmail.com**. Where processing relies on your consent, you may withdraw it without affecting earlier lawful processing. You may also complain to the relevant data protection authority.

For data that exists only on your device, use the controls described above; we cannot retrieve or delete it remotely. For external accounts and provider-held data, contact the relevant provider. We do not make automated decisions about you with legal or similarly significant effects.

## 10. Children

Music4Ever does not offer a service specifically directed at children. Use of external services must comply with their age requirements and any authorizations required by applicable law. If you believe a child's personal information has been improperly provided to us, please contact us so we can address it.

## 11. Changes and contact

We will update this policy when Music4Ever's data practices change and indicate the revision date. If a change requires a prominent notice or consent, we will communicate it before applying that processing.

**Responsible developer: LuDev**  
**Privacy and support: [ludeveloper97@gmail.com](mailto:ludeveloper97@gmail.com)**
