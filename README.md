# BillBook for Android

GST billing app for your phone: tax invoices with CGST/SGST/IGST, PDF invoices you can share on WhatsApp, stock, customers, customer dues with ageing, monthly GST summary, and backup/restore. Works fully offline. All data is stored on the phone.

## Get the APK without installing anything (easiest)

1. Create a free account at github.com.
2. Create a new repository (e.g. `billbook`), then on its page choose **Add file → Upload files**.
3. Unzip this project and drag **everything inside the `billbook-android` folder** into the upload box, including the hidden `.github` folder. (On Windows, turn on "Show hidden items"; on Mac press Cmd+Shift+. in Finder.) Click **Commit changes**.
4. Open the **Actions** tab. A run called "Build BillBook APK" starts by itself (if not, click it and press **Run workflow**). It takes about 5–8 minutes.
5. When it shows a green tick, open the run and download **BillBook-apk** at the bottom. Unzip it to get `app-debug.apk`.
6. Send the APK to your phone (WhatsApp to yourself, Google Drive or USB), tap it, and allow **Install unknown apps** when Android asks.

## Build on your own computer

Needs Node.js 20 or newer and Android Studio (with its bundled JDK 21).

```
npm install
npx cap add android
npm run android:icons
npx cap sync android
npx cap open android
```

In Android Studio: **Build → Build App Bundle(s) / APK(s) → Build APK(s)**. To try it on a connected phone, press the green Run button.

After changing `www/index.html`, run `npx cap sync android` again before building.

## Publishing on the Play Store

The APK above is a debug build for your own phones. For the Play Store you need a signed release build: in Android Studio use **Build → Generate Signed App Bundle / APK**, create a keystore (keep it safe, you need it for every update), and upload the `.aab` file in the Google Play Console ($25 one-time developer fee).

## Login with ID and password

To use the same bills on several phones, follow **SETUP-LOGIN.md** (free Firebase setup, about 10 minutes) and put your two keys in `www/config.js`.

## Using the app

- **More → Business details** first: name, GSTIN, state (decides CGST+SGST vs IGST), UPI ID, bank details, terms.
- **Items**: add what you sell with price, GST % and stock. Stock goes down when you bill.
- **New bill**: pick or add a customer, add items, tap **Save**. Then **Share PDF** sends the invoice to WhatsApp, email or anywhere.
- **Dues**: total outstanding, ageing (not due / 1–30 / 31–60 / 61–90 / 90+ days), receive payments (applied to the oldest bill first) and WhatsApp reminders.
- **More → GST reports**: monthly taxable value and tax by rate, B2B/B2C split, CSV export.
- **More → Backup & restore**: data lives only on the phone, so share a backup file to Google Drive regularly.

## Files

- `www/index.html` – the whole app
- `capacitor.config.json` – app name and ID (`in.billbook.app`; change it before publishing)
- `assets/` – app icon and splash screen
- `.github/workflows/build-apk.yml` – cloud build
