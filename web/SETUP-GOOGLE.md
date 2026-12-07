# BillBook web version – Gmail sign-in and Google Drive storage

The `web` folder is a BillBook website. You sign in with your Gmail, every change is saved to your own Google Drive (`BillBook › billbook-data.json`), and a backup copy is made each day in `BillBook › Backups` (the latest 60 are kept).

It is hosted free on GitHub Pages at:
`https://venkatchaluvaji-ai.github.io/BillBook/web/`

## 1. Turn on GitHub Pages (once)
1. In the BillBook repository: **Settings → Pages**.
2. Source: **Deploy from a branch**. Branch: **main**, folder **/ (root)**. Click **Save**.
3. After 1–2 minutes the site is live at the address above.

## 2. Create a Google Client ID (once, about 10 minutes)
1. Go to https://console.cloud.google.com and sign in with your Gmail.
2. Top bar: **Select a project → New project**. Name it `BillBook` → **Create**, then select it.
3. Search bar: type **Google Drive API** → open it → **Enable**.
4. Menu: **APIs & Services → OAuth consent screen** (also called **Google Auth Platform**) → **Get started**.
   - App name: `BillBook`, support email: your Gmail → Next
   - Audience: **External** → Next
   - Contact email: your Gmail → Next → agree → **Create**
5. **Data access → Add or remove scopes** → tick `.../auth/drive.file` (See, edit, create and delete only the specific Google Drive files you use with this app) → **Update → Save**.
6. **Audience → Test users → Add users** → add every Gmail that will use BillBook (yours, staff, accountant) → **Save**.
7. **Clients → Create client**
   - Application type: **Web application**, name `BillBook web`
   - **Authorized JavaScript origins → Add URI**: `https://venkatchaluvaji-ai.github.io`
   - **Create**, then copy the **Client ID** (ends with `.apps.googleusercontent.com`).

## 3. Put the Client ID in BillBook
1. In GitHub open `web/config.js` → pencil ✏️.
2. Replace `PASTE-YOUR-CLIENT-ID-HERE` with your Client ID (keep the quotes).
3. **Commit changes**. Wait a minute for Pages to update.

## 4. Use it
Open `https://venkatchaluvaji-ai.github.io/BillBook/web/` → **Sign in with Google** → choose your Gmail → allow Google Drive access.

- While the app is in "Testing", Google shows "Google hasn't verified this app". Click **Continue**. Only the Gmail IDs you added as test users can sign in.
- BillBook can only see the files it created itself. It cannot read anything else in your Drive.
- If sign-in does not open, allow pop-ups for the site.
- Open BillBook on one device at a time. If two devices change bills at once, BillBook asks which copy to keep.
- Restoring: **Business → Google Drive → Show backups → Restore**.
- The Drive data file uses the same format as the Android and desktop backup files, so it can be restored there too.
