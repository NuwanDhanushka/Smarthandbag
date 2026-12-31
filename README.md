# Smarthandbag

A smart bag with a Raspberry Pi inside and an Android app. The app shows where the bag is
and unlocks it remotely, and RFID tags help check that important items are inside.

## Setup

No keys or passwords are kept in this repository. Add your own:

1. **Firebase app config:** download `google-services.json` from your Firebase project and put it in `app/`.
2. **App secrets:** add these lines to `local.properties` in the main folder:

   ```
   maps.key=your Google Maps key
   mail.user=the address that sends the alerts
   mail.password=an app password for that address
   ```

3. **Raspberry Pi:** put your Firebase service account key at `python code/firebase/serviceAccountKey.json`,
   and set the address of your database before starting a script:

   ```
   export FIREBASE_DATABASE_URL=https://your-project.firebaseio.com/
   ```

Git ignores all of these files. The mail password is built into the app, so do not share an APK that contains a real one.
