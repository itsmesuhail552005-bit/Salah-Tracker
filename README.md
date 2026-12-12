# Salah Qadha Tracker — deployment package

A mobile-first installable web app with separate prayer balances, dated completion entries, day/week/month/year/all-time/custom reports, CSV export, JSON backup/restore, Firebase Authentication, Firestore cloud sync and Firestore offline persistence.

## Important: cloud setup is required

This package is a working app source, not a live hosted service. To enable accounts and cloud sync:

1. Create a Firebase project at https://console.firebase.google.com/.
2. Register a Web App in the project and copy its Firebase configuration.
3. In `app.js`, replace the five placeholder values in `FIREBASE_CONFIG` with the project's actual `apiKey`, `authDomain`, `projectId`, and `appId` (and any other fields Firebase gives you).
4. In Firebase Authentication, enable Email/Password sign-in.
5. Create a Cloud Firestore database.
6. Publish the contents of this folder using Firebase Hosting or another HTTPS static host.
7. Publish `firestore.rules` as the Firestore security rules. These rules make each user's data accessible only to that signed-in user.

Do not publish with the placeholder Firebase configuration. Do not make Firestore public.

## First use

Create your account, then enter your opening balance. The default total is 9,125. Divide that number among Fajr, Dhuhr, Asr, Maghrib and Isha; the five balances must add up to 9,125. The app intentionally does not guess how your 9,125 prayers are distributed.

## Data safety

- Each account has its own private data namespace.
- Firestore stores the opening balances and a dated activity ledger.
- Firestore's browser offline persistence can queue local writes and sync after reconnecting (subject to browser/device support and multi-tab constraints).
- Export the full JSON backup regularly and keep copies in at least two independent locations. CSV is provided for spreadsheet/report use.
- No cloud provider can guarantee data will exist forever. Keep independent backups and secure access to the email account used for sign-in.

## Reports

Day, Monday-start week, calendar month, calendar year, all-time and custom date range. Each report shows total completions, daily average, prayer-wise breakdown and activity history.
