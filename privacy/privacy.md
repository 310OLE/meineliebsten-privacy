# Privacy policy for the meineLiebsten app

**Last updated: December 2026**

This notice explains how the Android app **meineLiebsten** (package name `de.meineliebsten.meineliebsten`) handles data. The app is a personal recipe book. It stores your recipes, photos and settings on your device. There is no user account with us, no cloud and no server of the publisher.

---

## 1. Controller

The controller within the meaning of the General Data Protection Regulation (GDPR) is:

**Ole Toborg**  
Schumannstraße 55, 22083 Hamburg, Germany  
Email: toborgcncpts@outlook.de

---

## 2. What the app stores locally

The following data stays in the app’s private storage on your device (including the app documents folder and the device’s preferences). It is not sent to us.

### Recipes and the book

Titles, ingredients, instructions, servings, duration, date, sections, favourites, tips (improvements/specials), order and layout. There is also one optional draft if you create another recipe before the full version is unlocked. This data is kept in a file called `meineliebsten.json` in the app’s documents directory.

### Photos (polaroids) and profile picture

Photos you take with the camera or pick from the gallery are stored as copies in the `meineliebsten_photos` folder in the app’s documents directory. The same applies to an optional book profile (a name and a round profile picture, including a reduced original so you can adjust the crop later). The profile is voluntary and local only; it is not an account.

### Settings and your place in the book

Stored on the device: language (German or English), display mode (bright, dark, or home-screen wallpaper), the last place you opened in the book, and, if you have bought the full version, a local note of the purchase status (`owned` or `pending`).

### Temporary files

If you send the app a backup or recipe file (share or “open with”), the app copies it temporarily into the device cache so it can read the file.

Search, the servings calculator, the start animation and PDF creation all run on the device. No data is sent to the internet for those features.

---

## 3. Camera, gallery and files

You can add polaroids from the camera or the gallery. The book profile uses a picture from the gallery. The app uses Android’s system pickers (the camera app or the photo picker). In the Android configuration we have, the only declared permission besides internet is none for camera or storage; selection goes through the system dialogs.

The app only receives the images you explicitly choose, and stores them locally as copies. Originals in your gallery are left unchanged, unless you overwrite them yourself.

To import a backup, you can pick a zip file through the system file picker.

**Legal basis:** Article 6(1)(b) GDPR (use of the app features you start).

---

## 4. Importing a recipe from a link

When you use “From link” or share a recipe page from the browser into the app, the app loads the address you provided **directly from your device**. There is no publisher server or proxy in between.

The app reads publicly visible recipe markup (Schema.org/Recipe, typically JSON-LD) and may optionally download the first recipe image from that page and store it locally as a polaroid. Nothing is saved into your book until you have reviewed the draft in the form and confirmed it.

The website you open will at least see your IP address and that the page was requested. The app sends an ordinary browser-like user agent. Whether the connection is encrypted depends on the address you enter or share (https or http).

That website’s own privacy policy applies to how it handles your data. We have no control over which pages you load.

**Legal basis:** Article 6(1)(b) GDPR (the import feature you requested).  
**Permission:** The app needs the Android `INTERNET` permission, among other things for this request.

---

## 5. Backup, sharing and import

### Backing up the book

In Settings you can export a backup (a zip file with recipes, photos, an optional book profile and any draft). On Android this uses the system share sheet. You decide where the file goes (for example a files app, email or a messenger). The app does not upload the backup to a publisher cloud.

### Sharing a recipe

You can share a single recipe as an app package (zip) or as a PDF. This also uses the system share sheet. If you have set up a book profile, the package may include your profile name and a small sender picture so the recipient can see who sent the recipe. A favourite star is not included.

### Import and merge

You can open a backup or a received recipe package, or pick one in Settings. For a full backup you choose **Merge** (add) or **Replace**. Replace overwrites the recipes and photos on the device after an explicit confirmation. A single received recipe is first shown in a review form and is only saved after you confirm it.

Received files may contain personal details of the sender (such as a sender name and a small picture) if that person included a book profile.

What another app (messenger, email, cloud storage) does with a file you hand over through the share sheet is governed by that app’s terms. That transfer is initiated by you.

**Legal basis:** Article 6(1)(b) GDPR.

---

## 6. Full version and Google Play

After a limited number of free recipes, the app may offer a one-time full version through **Google Play Billing** (a one-off purchase, not a subscription). Payment details and checkout are handled solely by Google. The app never receives your payment data (for example a card number). It only asks Google for the purchase status and stores locally whether the full version is owned or a payment is still pending. The unlock also works offline; after a refund the local status may later return to the limit. Recipes are not deleted.

“Restore purchase” checks the same status through your Google account on Play. “Redeem code” opens Google Play’s redeem page (`https://play.google.com/redeem`), preferably in the Play app, otherwise in the browser.

Google Ireland Limited, or the Google company responsible for you, processes the data needed for the purchase under its own responsibility or as the store provider. Google’s privacy policy applies, currently at  
[https://policies.google.com/privacy](https://policies.google.com/privacy).

**Legal basis:** Article 6(1)(b) GDPR (carrying out the purchase and the unlock).  
The `INTERNET` permission is also used to talk to Google Play.

---

## 7. What the app does not do

The app

- does **not** create an account with us and has **no cloud of our own** and **no sync** through our servers (there are no such servers),
- contains **no ads**, **no analytics or tracking tools** and **no crash reporting** to us,
- does **not** read an advertising or device identifier that we would use,
- does **not** send us usage statistics.

The optional “home-screen wallpaper” display mode makes the app window transparent so the background shown by the system (blurred on newer devices) is visible behind the book. The app does not copy that background into its storage and does not analyse it.

---

## 8. Retention and deletion

Local data is kept for as long as the app is installed and you do not delete it yourself.

You can delete individual recipes and their photos in the app, remove photos from a recipe, and change or remove the book profile name and picture. Restoring a backup with “Replace” overwrites the current book. There is no separate “delete everything” control beyond that; **uninstalling** the app usually removes the app’s private storage on Android (recipes, photos, settings, the purchase note and the cache).

Backups, PDFs or recipe packages that you have deliberately saved or sent somewhere else are not removed by that. Deleting those copies is up to you or to the service you used.

A full-version purchase stays tied to your Google account on Play. After a reinstall you can get it back with “Restore purchase”.

---

## 9. This website

This privacy policy is provided as a static page hosted on GitHub Pages. We do **not** use our own cookies, trackers, fonts or third-party scripts here. When you open the page, the host of the site infrastructure (GitHub, Inc.) may process technical connection data such as your IP address in server logs. See [GitHub’s privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

---

## 10. Your rights

To the extent the GDPR applies, you have in particular the right to

- access (Article 15 GDPR)
- rectification (Article 16 GDPR)
- erasure (Article 17 GDPR)
- restriction of processing (Article 18 GDPR)
- data portability (Article 20 GDPR)
- object to processing based on Article 6(1)(f) GDPR (Article 21 GDPR)

Because the recipe data lives on your device, you can exercise most of these rights directly in the app (view, edit, delete, export). For requests that should reach us, write to toborgcncpts@outlook.de.

---

## 11. Complaint to a supervisory authority

You have the right to lodge a complaint with a data protection supervisory authority (Article 77 GDPR), in particular in the country where you live. The authority for the controller in Hamburg is:

**The Hamburg Commissioner for Data Protection and Freedom of Information (HmbBfDI)**  
Ludwig-Erhard-Straße 22, 20459 Hamburg, Germany  
https://datenschutz-hamburg.de  
Email: mailbox@datenschutz.hamburg.de

---

## 12. Children

The app is meant for people who keep their own recipe book. It is not designed to collect personal data from children under 16. There is no sign-up. If you let a child use the app, please keep an eye on which recipes, photos and links are used.

---

## 13. Changes

If the way data is handled changes in a material way, this notice will be updated and given a new date. The current version will be available at this address.

---
