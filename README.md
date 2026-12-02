# Food Item Tracker

React + Vite + Firebase (Auth, Firestore) + Framer Motion. AI chat runs through a Vercel serverless function.

## 1. Firebase (console.firebase.google.com)
1. Create a project, then add a **Web app** and copy its config into `.env` (see `.env.example`).
2. **Authentication > Sign-in method**: enable **Email/Password** and **Phone**. For testing, add test phone numbers under Phone.
3. **Authentication > Settings > Authorized domains**: add your Vercel domain.
4. **Firestore Database**: create it, then paste `firestore.rules` into the Rules tab and publish.

## 2. Run locally
```
npm install
npm run dev
```
The assistant needs `/api/chat`, so use `npx vercel dev` to test it locally.

## 3. Deploy to Vercel
1. Push to GitHub and import the repo in Vercel (framework: Vite).
2. Add environment variables: the four `VITE_FIREBASE_*` values and `ANTHROPIC_API_KEY`.
3. Deploy.

## Notes
- The Firebase web API key is meant to be public. Security comes from Firestore rules and authorized domains.
- Barcode scanning uses the browser BarcodeDetector API (Chrome/Android). Other browsers fall back to typing the code. Product data comes from Open Food Facts.
- Alerts fire while the app is open. Alerts when the app is closed need Firebase Cloud Messaging plus a scheduled Cloud Function.
- `/api/chat` is open to anyone who finds it. Before sharing widely, verify the Firebase ID token in that function.
