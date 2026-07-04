# NMPS Portal — Deployment Guide

This app is a single self-contained `index.html`. It already has Firebase
Firestore cloud-sync code built in — you just need to fill in your own
Firebase project's keys. Do these three steps in order: **Firebase → GitHub → Vercel**.

---

## 1. Firebase (cloud storage)

1. Go to https://console.firebase.google.com → **Add project** (free tier is enough).
2. In the left menu: **Build → Firestore Database → Create database**.
   - Pick any region close to you (e.g. `europe-west` or `nam5`).
   - Choose **Start in test mode** for now (you'll lock it down below).
3. Click the ⚙️ gear icon → **Project settings → General → Your apps → Add app → Web (`</>`)**.
   - Give it any nickname, no need for Firebase Hosting here.
4. Firebase will show you a config object like this — copy it:
   ```js
   const firebaseConfig = {
     apiKey: "AIza...",
     authDomain: "your-project.firebaseapp.com",
     projectId: "your-project",
     storageBucket: "your-project.appspot.com",
     messagingSenderId: "123456789",
     appId: "1:123456789:web:abcdef"
   };
   ```
5. Open `index.html`, find `FIREBASE_CONFIG` (search for `YOUR_API_KEY`), and paste your real values in.
6. In Firestore → **Rules**, replace the default rules with:
   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /nmpsPortal/database { allow read, write: if true; }
     }
   }
   ```
   This matches the app's own PIN-based login model — anyone with the link can read/write the one shared document, same as before but now it's shared across every device instead of per-browser.
7. Save. Once `FIREBASE_CONFIG` is filled in, the app auto-detects it and switches from "💾 Local only" to "☁️ Synced" the next time you open it.

⚠️ Test-mode Firestore rules expire after 30 days and lock everyone out. Set a calendar reminder to revisit the rules, or tighten them earlier (e.g. add Firebase Auth) once you're ready.

---

## 2. GitHub (source control)

From this folder:
```bash
git init
git add .
git commit -m "NMPS Portal - initial deploy"
```
Then create a new empty repo on https://github.com/new (don't add a README there), and push:
```bash
git remote add origin https://github.com/YOUR_USERNAME/nmps-portal.git
git branch -M main
git push -u origin main
```

---

## 3. Vercel (hosting)

**Easiest path — via the Vercel website:**
1. Go to https://vercel.com/new
2. Import the GitHub repo you just pushed.
3. Framework preset: **Other** (it's a static HTML file, no build step needed).
4. Click **Deploy**. You'll get a live URL like `nmps-portal.vercel.app`.

Every future `git push` to `main` will auto-redeploy.

**Or via CLI**, if you have Node installed:
```bash
npm i -g vercel
vercel login
vercel --prod
```

`vercel.json` is already included and sets no-cache headers so pupils/admins always get the latest version instead of a stale cached copy.

---

## After deploying

- Share the Vercel URL with staff/parents instead of the raw HTML file — this fixes the `file://` storage reliability issues you were seeing before.
- The sync badge in the top corner will show **☁️ Synced** once Firebase is live, meaning admin changes on one device appear on all devices in real time.
- Default admin PIN is `12345` — change it from inside the app after your first login.
