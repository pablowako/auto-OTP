# Auto-OTP

OTP code extractor for Android with per-app filtering and aggressive mode. Reads incoming notifications, identifies the OTP, and copies it to the clipboard — all on-device.

## Status

Auto-OTP is a fork of [SecureOTP](https://github.com/26JATIN/SecureOTP), maintained by [@pablowako](https://github.com/pablowako). It starts from SecureOTP's history (including the per-app filter / aggressive-mode work that landed via SecureOTP PR #7) and will diverge over time as features specific to this fork are added. There is no commitment to keep it in sync with upstream.

If you're looking for the original project, go upstream. If you want the variant that exposes per-app filtering and an aggressive detection mode, stay here.

## Features

- **Universal notification capture**: SMS, email, banking apps, messaging apps, payment apps — anything that posts a notification.
- **Smart extraction**: ignores phone numbers, dates, and tracking IDs to find the actual OTP. Supports the common formats:
  - `OTP for 2310990533 is 4279` → copies `4279`
  - `Your verification code: 123456`
  - `Use code 5678 to login`
  - Formatted codes like `12-34-56`
- **Per-app filtering**: choose one of three modes per installed app:
  - `Auto` — default OTP detection
  - `Off` — ignore notifications from this app entirely
  - `Max` — aggressive detection for apps that use short numeric or letter-only codes
- **Local-only**: no network calls, no analytics, no account, no internet permission requested.
- **Battery friendly**: event-driven via `NotificationListenerService`, short wake locks, coroutine-based.

## Requirements

- Android 8.0 (API 26) or higher.
- Notification Access permission.

## Install

1. Grab the APK from the [Releases](https://github.com/pablowako/auto-OTP/releases) page.
2. On modern Android you may need to disable Play Protect to install an unverified-developer APK: Play Store → profile → Play Protect → turn off.
3. Install the APK.
4. Open Auto-OTP, tap **Grant Notification Access**, find Auto-OTP in the list, enable it.
5. Toggle **Enable OTP Detection** to ON.

Auto-OTP installs under a separate package id (`com.pablowako.autootp`) from upstream SecureOTP (`com.otpextractor.secureotp`), so you can have both installed side by side.

## Build from source

```bash
git clone https://github.com/pablowako/auto-OTP
cd auto-OTP
./gradlew assembleDebug      # or gradlew.bat on Windows
```

Release builds expect a keystore — see `app/build.gradle.kts` for the `signingConfigs` block. The keystore file is not in the repo (intentionally — it's gitignored).

## Credits

Auto-OTP is built on top of [SecureOTP](https://github.com/26JATIN/SecureOTP) by [@26JATIN](https://github.com/26JATIN). The base OTP extraction engine, notification listener architecture, and most of the UI come directly from that project. All commits from upstream are preserved in this repo's history.

The per-app filter system and aggressive (`Max`) detection mode were contributed by @pablowako via [SecureOTP PR #7](https://github.com/26JATIN/SecureOTP/pull/7).

## License

Apache License 2.0 — see [LICENSE](LICENSE).
