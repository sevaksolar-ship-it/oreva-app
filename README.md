# OREVA members app: setup

1. Firebase: go to console.firebase.google.com, create a project. Build > Authentication > Get started > enable Email/Password.
2. Build > Firestore Database > Create database (production mode, region asia-south1). Open Rules, paste firestore.rules, Publish.
3. Project settings > Your apps > Add web app. Copy the config values into www/firebase-config.js.
4. Create an admin: first sign up in the app with your email. In Authentication > Users copy your User UID. In Firestore, create collection admins, document ID = that UID, with any field (for example ok = true). Repeat for each admin.
5. GitHub: create a free account and a new repository. Upload all files of this project (keep the .github folder).
6. In the repository open Actions > Build APK > Run workflow. After about 10 minutes download OREVA-apk from the run, unzip it and install app-debug.apk on a phone (allow install from unknown sources).

The APK is a debug build for direct sharing. A Play Store release needs a signed release build and a Google Play developer account.
