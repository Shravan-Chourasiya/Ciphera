 Firebase Project Setup
This guide walks through creating a new Firebase project for this app, finding the
environment-variable values it needs, and using that project in a deployment.
You can use the same values for local development if needed.
## 1. Create a Firebase project
1. Open the [Firebase Console](https://console.firebase.google.com/) and sign in
   with the Google account that should own the project.
2. Select **Add project** and enter a unique project name.
3. Follow the prompts to create the project. Google Analytics is optional for
   this app.
4. Open **Project settings** and note the **Project ID**. Use this same ID for
   `NEXT_PUBLIC_FIREBASE_PROJECT_ID` and `FIREBASE_PROJECT_ID`.
## 2. Create a Web app and copy its config
1. From the project overview, select **Add app** and choose the Web (`</>`)
   platform.
2. Give the app a recognizable nickname and register it. Firebase Hosting is
   optional; this application can be deployed separately, for example on Vercel.
3. In the Firebase SDK setup screen, choose the **Config** option. You can also
   return to it later under **Project settings → General → Your apps → SDK
   setup and configuration**.
4. Copy the config values into your deployment environment settings using this
   mapping:
   | Firebase Web config field | Environment variable |
   | --- | --- |
   | `apiKey` | `NEXT_PUBLIC_FIREBASE_API_KEY` |
   | `authDomain` | `NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN` |
   | `projectId` | `NEXT_PUBLIC_FIREBASE_PROJECT_ID` |
   | `storageBucket` | `NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET` |
   | `messagingSenderId` | `NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID` |
   | `appId` | `NEXT_PUBLIC_FIREBASE_APP_ID` |
These six values configure the browser Firebase SDK. Values prefixed with
`NEXT_PUBLIC_` are included in the client-side app, so do not put private keys
or other server credentials in them.
## 3. Enable Google sign-in
1. In the Firebase Console, open **Build → Authentication** and select **Get
   started** if prompted.
2. Open **Sign-in method**, select **Google**, enable it, choose a support email,
   and save.
3. In **Authentication → Settings → Authorized domains**, make sure the
   deployed app's domain is listed. Add your production domain and any preview
   or local development domains you use. Firebase commonly includes
   `localhost` for development; verify it is listed before testing locally.
## 4. Create the Firestore database
1. Open **Build → Firestore Database** and select **Create database**.
2. Choose the production mode option, then choose a database location close to
   your users. The location is difficult or impossible to change after the
   database is created, so check the choice before continuing.
3. Confirm that the database is created.
4. Deploy this repository's Firestore rules from the repository root. Install
   the Firebase CLI if you do not already have it, authenticate, then run:
   ```sh
   npm install -g firebase-tools
   firebase login
   firebase deploy --only firestore:rules --project YOUR_FIREBASE_PROJECT_ID
   ```
   Replace `YOUR_FIREBASE_PROJECT_ID` with the ID from step 1. The explicit
   `--project` argument targets the new project without changing this
   repository's `.firebaserc` default project.
## 5. Create the server-side Admin SDK credentials
The app's server routes use Firebase Admin SDK credentials as well as the Web
config. Treat the private key as a secret.
1. In the Firebase Console, open **Project settings → Service accounts**.
2. Select **Generate new private key** and confirm. Store the downloaded JSON
   file somewhere secure; do not commit it to the repository or upload it to a
   public location.
3. From that JSON file, copy these fields into server-only environment
   variables:
   | Service account JSON field | Environment variable |
   | --- | --- |
   | `project_id` | `FIREBASE_PROJECT_ID` |
   | `client_email` | `FIREBASE_CLIENT_EMAIL` |
   | `private_key` | `FIREBASE_PRIVATE_KEY` |
Use the values from the new project, not a service account from an old Firebase
project. If your deployment's environment-variable editor requires a single
line, replace each line break in `private_key` with the two characters `\n`.
The app converts those escaped line breaks when initializing the Admin SDK.
Do not add surrounding quote characters unless the deployment provider
specifically requires them.
## 6. Set the environment variables in the deployment
In your hosting provider's project settings, add all six `NEXT_PUBLIC_FIREBASE_*`
variables from step 2 and all three server-side variables from step 5. For
Vercel, add them under **Project → Settings → Environment Variables** and select
the environments where the app should use this Firebase project.
After saving the values, redeploy the app. The `NEXT_PUBLIC_` values are read
when the app is built, so changing them without a new deployment will not update
the already-built client app.
For local development, put the same values in `.env.development.local` at the
repository root. Do not commit this file; it is ignored by Git. Restart the
development server after changing environment values.
## 7. Check the project selection
The web app selects its Firebase project using `NEXT_PUBLIC_FIREBASE_PROJECT_ID`.
Server-side Admin SDK calls use `FIREBASE_PROJECT_ID` (or fall back to the
public project ID if it is not set). Keep these IDs and the Admin SDK
credentials from the same project.
The Firebase CLI has a separate default project in `.firebaserc`. The
`--project YOUR_FIREBASE_PROJECT_ID` argument in step 4 avoids changing that
file. If you prefer to change the CLI default for this working copy, run
`firebase use --add` and select the new project; this updates `.firebaserc`.
## Security and migration notes
- Never commit `.env` files, a service-account JSON file, or
  `FIREBASE_PRIVATE_KEY`. If a private key is exposed, revoke it in Google
  Cloud/Firebase and generate a replacement.
- Firebase Web config values are intended to identify the project used by the
  client SDK; they are not substitutes for authentication or Firestore
  security rules. Keep rules restrictive and review them before deployment.
- Switching the environment variables points the app at a different Firebase
  project; it does not copy Firestore documents, Firebase Authentication users,
  or other data from the old project. Plan and perform any required data
  migration separately before switching production traffic.