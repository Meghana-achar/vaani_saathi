<img width="662" height="896" alt="WhatsApp Image 2026-11-29 at 7 37 49 PM" src="https://github.com/user-attachments/assets/d542a772-5e33-40ed-ba6a-7b3d93847346" />
<img width="720" height="913" alt="WhatsApp Image 2026-11-29 at 7 37 48 PM" src="https://github.com/user-attachments/assets/1bab877f-d66e-48b2-bcdb-b5cd43359e6d" />
<img width="720" height="867" alt="WhatsApp Image 2026-11-29 at 7 37 48 PM (1)" src="https://github.com/user-attachments/assets/21552354-06d6-4a3c-ad74-e4bb945bb051" />
<img width="720" height="887" alt="WhatsApp Image 2026-11-29 at 7 37 47 PM" src="https://github.com/user-attachments/assets/04980c90-0224-4028-b26d-13a3ff893892" />
<img width="720" height="1003" alt="WhatsApp Image 2026-11-29 at 7 37 47 PM (2)" src="https://github.com/user-attachments/assets/9ea3fe1b-fc76-412a-968d-6a9a514e3aca" />
<img width="720" height="993" alt="WhatsApp Image 2026-11-29 at 7 37 47 PM (1)" src="https://github.com/user-attachments/assets/3810e825-8fbf-4cda-8083-b9892137d535" />
<img width="720" height="921" alt="WhatsApp Image 2026-11-29 at 7 37 46 PM" src="https://github.com/user-attachments/assets/32f6bc4f-8567-4f2a-b4a2-3a4155bbe69f" />
<img width="720" height="864" alt="WhatsApp Image 2026-11-29 at 7 37 45 PM" src="https://github.com/user-attachments/assets/8ea6f0ae-fcfc-4dcf-91c6-50bf0bb375cd" />
# Vaani Saathi

Voice-first Android app that reads OTPs aloud in Indian languages, so elderly and low-literacy users never have to hand their phone to a stranger. **Prototype.**

[**Download the APK**](https://github.com/Meghana-achar/vaani_saathi/raw/main/vaani-saathi-v0.5.0.apk) (v0.5.0, Android, sideload)

---

## The problem

People who cannot read English or small text hand their phone to a shopkeeper, neighbour or cyber-café operator to read out an OTP. That gives a stranger a one-time credential for bank transfers, UPI mandates, Aadhaar updates or a SIM swap.

- OTP SMS messages arrive in English, in small type, often valid for only 10 minutes.
- Elderly and low-literacy users cannot read them, so they hand over the phone.
- The helper can read, screenshot, forward or misuse the code, and the owner cannot check.
- OTP autofill helps people who can read. It does not help people who cannot.

## The solution

Vaani Saathi lets the owner hear their OTP on their own phone, in their own language, digit by digit, without anyone else touching it. It is designed to refuse to read for a different voice.

## What it does

| Step | Screen | Behaviour |
|---|---|---|
| 1 | Language | Six large, flag-free script tiles. The prompt is spoken in each language. |
| 2 | Voice enrolment | The owner says a short phrase 3 times. Clips are used for timing only and deleted immediately. Setup is saved once and never asked again. |
| 3 | Consent | One spoken permission for reading messages, then Android's SMS permission dialog. |
| 4 | Main | One 240 px microphone button and nothing else. |
| 5 | Conversation | "Nanna OTP odhu" → "ಯಾವ OTP?" → "Aadhaar OTP" → digits one by one → repeat offer → "never share this OTP". |
| 6 | Voice check | A different speaker gets "Voice not recognized" and no OTP, no hints and no PIN fallback. *(Speaker matching is simulated in this prototype. See [What is simulated](#what-is-simulated).)* |
| 7 | Poor audio | Low confidence → "please repeat, or move to a quieter place" with tries left. After 3 failures → trusted-person PIN. |

### The Kannada example

```
User:  Nanna OTP odhu                  (read my OTP)
App:   ಯಾವ OTP?                         (which OTP?)
User:  Aadhaar OTP
App:   ನಿಮ್ಮ ಆಧಾರ್ OTP: ಆರು, ಎಂಟು, ನಾಲ್ಕು, ಎರಡು, ಮೂರು, ಆರು.
       684236.
       ಇನ್ನೊಂದು ಸಲ ಕೇಳಬೇಕಾ?              (repeat?)
       ಈ OTP ಅನ್ನು ಯಾರಿಗೂ ಹೇಳಬೇಡಿ.        (never share this OTP)
```

Spoken digit words for the same code:

| Language | Speech | 684236 |
|---|---|---|
| Kannada | kn-IN | ಆರು, ಎಂಟು, ನಾಲ್ಕು, ಎರಡು, ಮೂರು, ಆರು |
| Hindi | hi-IN | छह, आठ, चार, दो, तीन, छह |
| Tamil | ta-IN | ஆறு, எட்டு, நான்கு, இரண்டு, மூன்று, ஆறு |
| Telugu | te-IN | ఆరు, ఎనిమిది, నాలుగు, రెండు, మూడు, ఆరు |
| Malayalam | ml-IN | ആറ്, എട്ട്, നാല്, രണ്ട്, മൂന്ന്, ആറ് |
| Indian English | en-IN | six, eight, four, two, three, six |

## Languages

**Shipped:** Kannada, Hindi, Tamil, Telugu, Malayalam, Indian English.

Each language is one file in `src/i18n/languages/` holding the UI strings, every spoken line and the ten digit words. Adding another language (Bengali, Marathi, Gujarati, Urdu, Punjabi, Odia, Maithili, Assamese) means copying one file and adding it to the registry. No screen or service contains language-specific logic. A language with weak device TTS can set `tts: { quality: 'weak', useHindiDigits: true }`, and the app then speaks Hindi digits and says so.

## Bank OTPs

Bank OTPs work for all banks, not only the demo senders:

- Sender ids are recognised (VM-HDFCBK, AD-SBININ, AX-ICICIB, VK-AXISBK, JM-KOTAKB, AD-CANBNK, AD-UNIONB, AD-IDFCFB, AD-YESBNK, AD-INDUS, …).
- Transaction wording in the body also classifies a message (bank, netbanking, a/c, txn, debit, credit, IMPS, NEFT, RTGS, card).
- Any code length from 3 to 10 digits is read exactly as received. 4, 6 and 8 are typical.
- Amounts, balances, card-ending digits, years and phone numbers are rejected even when they sit next to the OTP. The common format `OTP for txn of Rs 4000 is 123456` is handled.
- If several bank OTPs arrived, asking for "bank OTP" reads the newest one.

Parsing is covered by 19 bank templates plus a 32-message corpus (HDFC, SBI, ICICI, Axis, Kotak, PNB, BoB, Canara, Union, IDFC First, Yes, Federal, IndusInd, RBL, UCO, IOB, Amex).

## Real-device test

The v0.5.0 APK has been installed and run on a physical Android phone.

| Item | Result |
|---|---|
| Phone model | **[PHONE MODEL]** |
| Android version | **[ANDROID VERSION]** |
| Language tested | **[LANGUAGE]** |
| Message source | **[PHONE SMS (real inbox) / DEMO MESSAGES]** |
| Flow tested | **[e.g. enrolment → read my OTP → which OTP → digits spoken]** |
| Issues seen | **[none / list them]** |

*Fill in the bracketed values with what you actually observed. Only list what you tested.*

## Install on Android

### Option 1: Use the included APK

1. [Download `vaani-saathi-v0.5.0.apk`](https://github.com/Meghana-achar/vaani_saathi/raw/main/vaani-saathi-v0.5.0.apk) to your phone.
2. Open it and allow **Install unknown apps** if Android asks.
3. First run: choose a language → speak the enrolment phrase three times → allow SMS.
4. The header shows the version (v0.5.0). The badge shows **PHONE SMS** (or **DEMO MESSAGES** if SMS permission is refused).
5. Send yourself an OTP, tap the mic and speak.

The prototype is signed with the Android debug keystore. That is fine for sideloading but not for Google Play.

### Option 2: Build it yourself

A microphone and SMS access require native code, so Expo Go is not enough.

```bash
npm install
npx expo prebuild --platform android
cd android && ./gradlew assembleRelease
# android/app/build/outputs/apk/release/app-release.apk
```

Or with EAS (no Android Studio):

```bash
npm install -g eas-cli
eas login
eas build --platform android --profile preview   # preview profile builds an APK
```

### Emulator

```bash
adb install -r vaani-saathi-v0.5.0.apk
adb emu sms send 123456 "OTP for transaction of Rs 4000 is 123456."
```

## Web preview

```bash
npm run web          # or: npm run export:web && npx serve dist
```

The web build has no SMS inbox and, on most desktop browsers, no microphone. A clearly labelled prototype test panel lets you tap the sentence you would have said. It is for reviewing the flow, not for real use.

## Docker

```bash
docker build -t vaani-saathi .
docker run --rm -p 8080:8080 vaani-saathi   # http://localhost:8080
```

The image builds the Expo web export and serves it with nginx on port 8080. It runs the web preview only, not the Android app.

## Project structure

```
vaani-saathi/
├── App.tsx                      # setup router: language → enrol → consent → main
├── app.json                     # Expo config, permissions, permission text
├── src/
│   ├── config/appConfig.ts      # ALL thresholds and tuning in one file
│   ├── config/theme.ts          # high-contrast colours, 24pt+ type
│   ├── i18n/                    # one LanguagePack per language + registry
│   ├── data/mockSmsInbox.ts     # 4 clearly marked demo messages
│   ├── services/
│   │   ├── conversationEngine.ts   # pure reducer: dialogue + safety rules
│   │   ├── intentRecognition.ts    # constrained intents + confidence
│   │   ├── voiceAuth.ts            # SIMULATED speaker check, one threshold
│   │   ├── sms/                    # native bridge + OTP parser + mock fallback
│   │   ├── stt.ts                  # speech recogniser (Android SpeechRecognizer)
│   │   ├── speech.ts               # expo-speech, whole-message utterances
│   │   ├── recorder.ts             # expo-av enrolment clips, deleted after use
│   │   └── storage.ts              # AsyncStorage + JSON backup, no OTPs
│   ├── components/              # BigButton, MicButton, OtpDisplay, PinPad, DemoPanel
│   ├── screens/                 # Language, Enrollment, Consent, Main
│   └── state/                   # AppContext, useSmsInbox
├── modules/sms-reader/          # local Expo module (Kotlin) reading the inbox
├── test/                        # 78 node:test cases, no emulator needed
├── Dockerfile / nginx.conf
└── eas.json
```

## How it works

- **Intents, not free transcription.** Speech recognition is unreliable on cheap phones and with elderly voices, so the app only recognises a small phrase set (read OTP, which OTP, repeat, stop, yes) with a confidence score. Below the threshold it asks again instead of guessing.
- **One pure conversation reducer.** Voice rejection, retries, PIN fallback and clearing the OTP are unit-tested without a phone.
- **Speech-to-text through Android's SpeechRecognizer** (via `expo-speech-recognition`), so there is no API key and no per-minute cost. Where an offline language pack is installed, recognition runs on the device. Where it is not, Android may use Google's online speech service, which is controlled by the phone, not by this app.
- **Digit-by-digit TTS.** The whole OTP message is spoken as one utterance so a 6- or 8-digit code can never be cut short, with the digits also shown in large boxes.
- **Setup persists twice.** Language, voice profile and consent are written to AsyncStorage and to a JSON file. Enrolment auto-saves at the third sample, so setup is asked once.

## Privacy

- No backend, no analytics, and the app makes no network call with message or voice data.
- OTPs live in React state only while being read. Stop, reset and mismatch clear them.
- Message bodies are parsed in memory and dropped. Only the digits and a category are kept.
- Enrolment clips are deleted immediately. The profile is a placeholder, stored on the device.
- A mismatch reveals nothing: not the digits, not the sender, not which OTP.
- Speech recognition is performed by Android's recogniser. Whether it runs fully offline depends on the phone and the installed language packs.

## Accessibility

- Touch targets are at least 80 px. The microphone is 240 px.
- Text is never below 24 pt, in a high-contrast dark theme.
- Every message is spoken and shown. No reading is required during setup.
- One box per OTP digit on a single row, sized to the screen, so a code can never wrap or clip.
- Accessible roles and labels on every control. The OTP card is a live region read as one number.

## Testing

```bash
npm test          # 78 tests
npm run typecheck
```

Coverage includes the Kannada, Tamil, Hindi and English end-to-end flows, the mismatch path leaking no OTP, 3-strike poor audio → PIN, wrong and correct PIN, SMS parsing (amounts, phones, promos, 4/6/8 digits), 19 bank templates, language completeness, and the shared voice threshold.

**Last verified state:** 78/78 tests pass, `tsc --noEmit` is clean, the release APK builds (versionName 0.5.0, versionCode 5), and the APK has been installed and run on a physical Android phone (see [Real-device test](#real-device-test)).

## What is simulated

| Piece | Status |
|---|---|
| SMS inbox | Real on Android (READ_SMS). Web and Expo Go use four clearly marked demo messages. |
| Microphone / speech recognition | Real on an Android build. Unavailable in Expo Go and web, where a test panel is shown instead. |
| Voice enrolment | Real recording, but the "profile" is a placeholder (no speaker model). |
| Speaker verification | **Simulated** scores (owner 0.91, different person 0.28, against a 0.72 threshold). It does not provide real voice security yet. |
| Trusted-person PIN | Demo PIN `1234` in `appConfig.ts`. |
| TTS | Real `expo-speech`, if the phone has the language voice installed. |

## Known limitations

- **Speaker verification is simulated.** A real model needs on-device embeddings and anti-spoofing.
- `READ_SMS` is fine for a sideloaded prototype but restricted on Google Play. For Play, use the SMS User Consent API (or SMS Retriever) and keep the same JS interface.
- Alphanumeric OTPs (letters) are not supported. Numeric codes of 3 to 10 digits are.
- Tamil, Telugu and Malayalam speech needs the matching TTS voice installed in Android settings.
- The Android build is debug-signed, not production-signed.
- The intent phrase table is short. It is not natural-language understanding.
- Real-device testing so far covers one phone. Behaviour on other makes, low-end devices and noisy places is untested.

## Production checklist

- [ ] Replace `READ_SMS` with the SMS User Consent API and declare SMS data use in the Play Data safety form.
- [ ] Ship a real on-device speaker-embedding model with liveness and anti-spoofing.
- [ ] Calibrate the threshold on elderly and multilingual voices and publish FAR and FRR.
- [ ] Bundle or guide installation of Indian TTS voices.
- [ ] Test on low-end Android 8 to 13 devices in noisy environments.
- [ ] Field-test with low-literacy users and audit iconography, pace and repeat behaviour.
- [ ] Generate a production keystore and signed App Bundle.

## Prototype disclaimer

This is a project prototype, not a product. It is not affiliated with UIDAI, NPCI, any bank or any SMS provider. Do not use it with real financial credentials beyond your own testing.
