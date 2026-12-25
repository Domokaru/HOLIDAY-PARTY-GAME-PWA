# Deploying Team Morrissey Holiday Blast to Firebase (`holiday-party-2`)

This repository is disconnected from the old Google AI Studio Firebase project and pre-configured for **`holiday-party-2`** using the **`(default)`** Cloud Firestore database.

## Included Firebase Files

| File | Purpose |
| :--- | :--- |
| `.firebaserc` | Targets Firebase project `holiday-party-2` |
| `firebase.json` | Configures Firebase Hosting (`dist/`), Cloud Firestore (`(default)`), and Realtime Database rules |
| `firestore.rules` | Security rules for `rooms/USAA`, `players`, `strokes`, `secrets/current`, `triviaBank/default`, and `drawingBank/default` |
| `firestore.indexes.json` | Firestore index definitions required by Firebase CLI deployments |
| `database.rules.json` | Optional Realtime Database rules |
| `firebase-blueprint.json` | Schema documentation for all Firestore collections |
| `firebase-applet-config.json` | Default client config template for `holiday-party-2` (`(default)` Firestore) |
| `.env.example` | Environment variable template for local dev / CI builds |

---

## Prerequisites

1. **Node.js 20+** (`node -v`)
2. **Firebase CLI** installed globally:
   ```bash
   npm install -g firebase-tools
   ```
3. In the [Firebase Console for `holiday-party-2`](https://console.firebase.google.com/project/holiday-party-2/overview):
   - **Cloud Firestore** database created as **`(default)`** (Native/Standard mode).
   - **Web App** registered under **Project Settings → Your apps → Web (`</>`)** so you have its `apiKey` and `appId`.
   - *(No Firebase Authentication sign-in provider setup is required — this version uses room-code entry: `USAA`, `USAA123`, `USAA321`.)*

---

## Step 1: Install Dependencies

```bash
npm install
```

---

## Step 2: Add Your `holiday-party-2` Web App Credentials

Choose either **`.env`** (recommended for local builds/CI) or **`firebase-applet-config.json`**:

### Option A: `.env` (Recommended)
```bash
cp .env.example .env
```
Open `.env` and replace only the two placeholders from **Firebase Console → Project Settings → Your apps → Web app**:
```env
VITE_FIREBASE_API_KEY="AIza..."
VITE_FIREBASE_APP_ID="1:15999243176:web:..."
```
*(All other values — `holiday-party-2`, `15999243176`, `(default)` — are already filled in.)*

### Option B: `firebase-applet-config.json`
Replace `"YOUR_FIREBASE_API_KEY"` and `"YOUR_FIREBASE_APP_ID"` directly in `firebase-applet-config.json`.

---

## Step 3: Build & Verify

```bash
npm run lint
npm run build
```

*(Optional)* Preview locally:
```bash
npm run dev
```

---

## Step 4: Deploy to Firebase (`holiday-party-2`)

1. Log in to Firebase CLI:
   ```bash
   firebase login
   ```

2. Deploy **Cloud Firestore rules, indexes, and Firebase Hosting**:
   ```bash
   firebase deploy --only firestore,hosting
   ```

   Or deploy **everything** (Hosting, Firestore rules/indexes, and Realtime Database rules in `database.rules.json`):
   ```bash
   firebase deploy
   ```

---

## Step 5: Verify Your Live Site

Once deployment finishes, open `https://holiday-party-2.web.app/`:

1. Enter **`USAA123`** to open the **Game Master Console** (`/host`) — this automatically creates `rooms/USAA` and seeds `triviaBank/default` and `drawingBank/default` into Firestore.
2. Enter **`USAA321`** in another tab to open the **Presenter Screen** (`/presenter`) — verify the QR code points to your live URL.
3. Enter **`USAA`** on a phone (or scan the QR code) to join as a player and run a test round.
