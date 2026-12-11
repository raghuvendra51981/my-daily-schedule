# My Daily Schedule – Android PWA starter

## Features
- Add date, time, work agenda; list, complete and delete schedules.
- Server-side storage in data.json.
- Server checks each minute and sends Web Push in the 15-minute reminder window.
- Optional WhatsApp Cloud API template message.
- Hinglish speech synthesis when the app is open/foregrounded.
- Installable PWA for Android.

## Run
1. Install Node.js 20+.
2. Run `npm install`.
3. Copy `.env.example` to `.env`.
4. Generate VAPID keys: `npx web-push generate-vapid-keys`; add them to `.env`.
5. Run `npm start`; open `http://localhost:3000`.

Production requires HTTPS and a continuously running server. Set server timezone to Asia/Kolkata (`TZ=Asia/Kolkata`) and use persistent storage.

## WhatsApp
Configure Meta WhatsApp Business Cloud API credentials in `.env`. Create and approve a template named `schedule_reminder` with two body parameters (agenda and time), and configure the matching language code. The recipient must opt in. The number entered in the app must include country code, digits only.

## Important reliability and security notes
- This is a starter project, not an already-hosted/activated phone app.
- Web Push needs VAPID keys, HTTPS and Android notification permission.
- WhatsApp needs a Meta Business setup, approved template and user opt-in.
- Browser speech synthesis is not guaranteed when Android is locked or the app/browser is closed. For reliable locked-screen spoken alarms, build a native Android app with exact-alarm and audio permissions.
- Add login/authentication, database persistence, backups and secure deployment before real personal use. Do not expose API secrets in client code.
- The current demo stores the WhatsApp number per schedule; restrict access before deployment.
