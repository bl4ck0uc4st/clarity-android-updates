# Clarity 1.5 for Android

[Download Clarity 1.5](https://raw.githubusercontent.com/bl4ck0uc4st/clarity-android-updates/main/Clarity-1.5.apk) · Android 13 or newer · English and Gujarati

This experimental listening app works with compatible Bluetooth earbuds. Start with very low volume. Stop immediately for discomfort, ringing, echo or feedback. Clarity cannot diagnose or treat hearing loss. [Seek immediate medical care for sudden hearing loss.](https://www.nidcd.nih.gov/health/sudden-deafness)

## New in 1.5

**Connect your earbuds, end calls on this phone, check the name on screen and tap Start listening.** Allow the microphone and notifications if asked. Wait for Listening before locking your phone. To stop, use the large button or the notification.

**બડ્સ જોડો અને ફોન પરનો કૉલ પૂરો કરો. Clarity ખોલો. બડ્સનું નામ તપાસો અને ‘સાંભળવાનું શરૂ કરો’ દબાવો.** ‘સાંભળી રહ્યા છો’ દેખાય પછી ફોન લૉક કરો. બંધ કરવા ‘બંધ કરો’ દબાવો. અવાજની તપાસ કરવાની જરૂર નથી.

- The main screen keeps the listening button, ear selection and volume controls within reach. Tap **ગુજરાતી** or **English** to change language.
- Clarity recommends a connection when it can identify the earbuds. If a matching voice connection is available after a failed start, tap **Try again**. The app never starts itself or silently switches to the phone microphone.
- **More** contains microphone choice, manual connections, bass, treble, theme, connection help and optional Sound check. **Back to listening** leaves the test without starting the mic.
- Sound check keeps its low, fixed volume limit. If the volume is too high, **Lower media volume** can reduce the phone’s media volume for that device with your permission. It stays reduced. Starting tones requires a separate tap.

## Included since 1.4

- **Quiet start** replaces both live volume blocks. Media and call audio fade in over 1.5 seconds after the microphone and earbuds are verified. Clarity softens its own playback at higher volume settings and leaves your phone volume unchanged. Start low, then adjust with + and −.
- Listening continues through volume changes. The separate Sound check still requires a low, fixed volume.
- **Bluetooth fixes** from the 1.3 test build are included.

- **Check connection** shows what Android offers for playback, LE microphone use and call audio. It also reports microphone permission. A playback-only connection now has its own instructions.
- **Buds mic** can try LE Audio or classic Bluetooth call audio when Android offers those options. The app waits up to 30 seconds for the matching microphone. Audio stays muted while it verifies both the input and output. Some devices may still expose only playback.

## Included since 1.2

- **Dark mode** is available under **More**. Choose System, Light or Dark. Your preference is saved in either language.
- **Separate single-earbud volume** keeps Left only and Right only adjustments independent from Both earbuds. Update the volume using the − and + controls. The unused bud belongs in its case.
- **Sound check** can offer a single, optional 1 dB step for the side where tones were harder to hear. This choice is independent of the two-ear balance. It requires confirmation, never starts listening, and cannot raise the guided setting past +1 dB. This step is a user preference. The comparison cannot tell you how much amplification is safe.

## Updating from 1.1 through 1.4

Stop listening, open **App updates → Check now**, choose **Update**, and review the Android installer. Reopen Clarity and check the version number at the bottom. GitHub may take a few minutes to show a new release.

## Other features

- **Buds mic** requests a compatible earbud microphone and stops if the selected route cannot be verified. Bluetooth call audio is mono and may suppress nearby voices. Actual performance depends on the device. For conversations, compare with the earbuds’ own Ambient sound while Clarity is stopped.
- **Phone mic** is a separate, manual option for a phone placed near a speaker.
- **Sound check** uses both earbuds and quiet tones to suggest relative playback balance. The **Apply balance** choice for both ears can only keep or reduce existing levels. It does not calibrate the earbuds or measure hearing.
- **App updates** checks for a newer signed version when opened, at most once every six hours after a successful check. Automatic checks can be turned off. Downloads require a tap and Android installation approval. Version 1.0 users need to install this APK manually once, keeping their existing installation.

Clarity does not record to files or transmit microphone audio or sound check responses. Settings stay on the device. Online checks and downloads contact GitHub, which receives standard network request information.

## Verify the download

- Package `app.clarity.listen`
- APK SHA-256 `4cd2c79455b4f85b523f7cb26629725916413f8936cecf6aa6274921d5264c41`
- Signing certificate SHA-256 `e34152f89b2f0ed7d969e8b3ed4544964c314bfd9e46f163a5a01b49be9296eb`

The [signed release metadata](latest.txt) includes the version, byte length and SHA-256 of this download. The installed app verifies this metadata against its own signing certificate and verifies the downloaded package before handing it to Android.
