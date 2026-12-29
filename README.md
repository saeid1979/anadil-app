# anadil-app

Automatic updates for a small, unofficial Android study app that arranges the lessons of a Telegram channel for its members.

- `update.json` lists the newest version. It is signed with the app's key, and the app ignores anything without a valid signature.
- `ui/` is the app's page, `apk/` is the full app.

No lesson audio, video or full lesson text is stored here. Each member signs in with their own Telegram account, and the app only opens for members of the channel.

The app uses the Telegram API and is part of the Telegram ecosystem. It is not an official Telegram app and is not made by the channel's teacher.

Third-party parts: TDLib (Boost Software License 1.0), Vazirmatn font (SIL OFL 1.1), some word meanings from English Wiktionary (CC BY-SA 3.0).
