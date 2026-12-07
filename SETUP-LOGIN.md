# BillBook – ID & password login (same bills on every phone)

BillBook keeps your bills in a free Google **Firebase** database that belongs to you.
Log in with the same ID and password on any phone and you see the same bills.
Setup takes about 10 minutes and is done once.

## 1. Create your Firebase project
1. Open https://console.firebase.google.com and sign in with your Gmail.
2. Click **Create a project** (or **Add project**). Name: `BillBook` → Continue.
3. Turn **Google Analytics** off → **Create project** → Continue.

## 2. Switch on ID + password login
1. Left menu: **Build → Authentication → Get started**.
2. **Sign-in method** tab → **Email/Password** → turn on the first switch (**Enable**) → **Save**.

## 3. Create the database
1. Left menu: **Build → Firestore Database → Create database**.
2. Location: **asia-south1 (Mumbai)** → Next.
3. Choose **Start in production mode** → **Create**.
4. Open the **Rules** tab, delete everything, paste this, and click **Publish**:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid}/{doc=**} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

These rules mean each ID can only see its own bills.

## 4. Copy your two keys
1. Click the **gear ⚙ → Project settings** (top left).
2. Under **Your apps**, click the **</>** (Web) icon. App nickname: `BillBook` → **Register app**.
3. You'll see `firebaseConfig = { apiKey: "...", authDomain: "...", projectId: "...", ... }`.
   Copy the **apiKey** and **projectId** values.

## 5. Put the keys in BillBook
1. On GitHub open `www/config.js` → pencil ✏️.
2. Replace `PASTE-API-KEY-HERE` and `PASTE-PROJECT-ID-HERE` with your values (keep the quotes):
   ```
   window.BILLBOOK_FIREBASE = {
     apiKey: 'AIzaSy....',
     projectId: 'billbook-12345'
   };
   ```
3. **Commit changes**. GitHub builds a new APK (Actions tab → green ✓ → Artifacts).

## 6. Use it
- **First phone:** open BillBook → **Create new ID** → choose an ID (e.g. `srisai`) and a password (6+ characters).
  If the phone already has bills, they are uploaded to your ID automatically.
- **Other phones:** install the same APK → **Log in** with the same ID and password. All bills appear.
- The ☁ badge at the top shows **Synced**, **N to upload** or **⚠ Not synced** (offline). BillBook keeps working offline and uploads later.
- **More → Account**: Sync now, Change password, Log out.
- If you use an **email address** as the ID, "Forgot password?" sends a reset email. With a plain user name, reset the password in Firebase → **Authentication → Users** (⋮ → Reset password is only for emails, so delete the user and create it again, or use an email ID).

## Notes
- The free Firebase plan (Spark) is plenty for a shop: 50,000 reads and 20,000 writes per day.
- Changing the password makes other phones log in again.
- Use one ID per business. Everyone who knows the ID and password can see and change the bills.
- Keep taking a backup file now and then (More → Backup & restore) as an extra copy.
