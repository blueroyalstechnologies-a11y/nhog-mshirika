# NHOG MSHIRIKA

Starter application for New House of Grace International.

## Technology
- React + TypeScript + Vite
- Firebase Authentication, Cloud Firestore and Storage
- React Router
- Capacitor configuration placeholder for later Android/iOS packaging

## Run locally or in GitHub Codespaces

1. Create a Firebase project and register a Web app.
2. Copy `.env.example` to `.env.local`.
3. Add the Firebase Web App configuration values to `.env.local`.
4. Install dependencies and start the app:

```bash
npm install
npm run dev -- --host 0.0.0.0
```

5. Check production compilation:

```bash
npm run build
```

## Firebase setup
Enable Email/Password authentication. Create a Cloud Firestore database and enable Storage.
Update `.firebaserc` with your actual Firebase project ID, or run `firebase use --add`.

Deploy rules and hosting after reviewing them:

```bash
npm install -g firebase-tools
firebase login
firebase use --add
firebase deploy --only firestore:rules,firestore:indexes,storage
firebase deploy --only hosting
```

Cloud Functions are intentionally a separate later phase. M-Pesa Daraja must be implemented server-side with secrets stored in Functions secrets/configuration. Never put Daraja credentials or service-account JSON in this repository or frontend environment.

## Current scope
This is a functional starter foundation: responsive church home page, public module navigation, Firebase email/password registration and sign-in, member profile, and protected member route. Events, sermons, prayer, counselling, Bible, live streaming, giving and admin sections are starter placeholders to be implemented and tested in later phases. It is not yet a production-ready church management system.

## Roles and security
Public registration always creates a `member` role with `pending` status. Elevated access must be assigned by a trusted administrator using Firebase Admin SDK/custom claims in a secure backend. Do not trust a role supplied by the browser.
