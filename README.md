# My Tasks

A to-do app that installs on your phone and PC and keeps them in sync. You don't need a Claude account or any login.

- **Hosting:** a free website on GitHub Pages.
- **Syncing:** a free Firebase database from Google. Your devices are linked by a 16-character **sync code** that you type once on each device.
- **Offline:** it works without internet and catches up when you're back online.

Setup takes about 15 minutes the first time. You only need a Google account (for Firebase) and a free GitHub account.

---

## Step 1: Create a Firebase project

1. Go to **https://console.firebase.google.com** and sign in with your Google account.
2. Click **Create a project** (or **Add project**). Name it `my-tasks`.
3. When it asks about **Google Analytics**, switch it **off**. Then click **Create project**.

The free "Spark" plan is enough, and you don't need to add a card.

## Step 2: Get your config and paste it into `config.js`

1. On your project's home page, click the **web icon `</>`** ("Add app" → Web).
2. Give it a nickname such as `my-tasks-web`. **Don't** tick Firebase Hosting. Click **Register app**.
3. Firebase shows some code containing `const firebaseConfig = { ... };`. Copy only the part from `{` to `}`.
4. Open **`config.js`** in Notepad (or VS Code) and change this line:
   ```js
   window.FIREBASE_CONFIG = null;
   ```
   so that it reads:
   ```js
   window.FIREBASE_CONFIG = { apiKey: "...", authDomain: "...", projectId: "...", storageBucket: "...", messagingSenderId: "...", appId: "..." };
   ```
   Paste your own values, then save the file.

## Step 3: Turn on Anonymous sign-in

This step is what lets the app work without a login screen.

1. In the Firebase left menu, go to **Build → Authentication → Get started**.
2. Open the **Sign-in method** tab, choose **Anonymous**, switch it to **Enable**, and click **Save**.

## Step 4: Create the database and add the security rules

1. In the left menu, go to **Build → Firestore Database → Create database**.
2. For the location, pick **asia-south1 (Mumbai)**, or whichever is closest to you. You can't change it later.
3. Choose **Start in production mode** and click **Create**.
4. Open the **Rules** tab. Delete everything in it, then paste in the whole contents of **`firestore.rules`** and click **Publish**.

## Step 5: Put the app online with GitHub Pages

1. Sign up or sign in at **https://github.com**.
2. Click **+ → New repository**. Name it `my-tasks`, set it to **Public**, and click **Create repository**.
3. On the next page, click **"uploading an existing file"**. Drag in **all the files from this folder** (the files themselves, not the zip). Then click **Commit changes**.
4. Go to the repo's **Settings → Pages**. Under **Build and deployment**, set **Source: Deploy from a branch** and **Branch: main**, folder **/ (root)**, then click **Save**.
5. Wait 1–2 minutes and refresh the page. Your app's address appears at the top, like:
   **`https://YOUR-USERNAME.github.io/my-tasks/`**

Then go back to Firebase, open **Authentication → Settings → Authorized domains**, click **Add domain**, and add `YOUR-USERNAME.github.io`. This is just a precaution.

## Step 6: Install it and link your devices

**On your PC (Chrome or Edge)**
1. Open your app's address.
2. Click the **install icon** at the right end of the address bar, or the **Install app** button at the bottom of the page.
3. The app asks you to sync. Click **Create sync code**, then **Copy code**, and keep the code somewhere safe.

**On an Android phone (Chrome)**
1. Open the same address.
2. Tap **⋮ → Install app** (or **Add to Home screen**).
3. Open the app from your home screen. Tap **Not synced yet**, type your code under **Already set up on another device?**, and tap **Join**.

**On an iPhone (Safari)**
1. Open the same address in **Safari**.
2. Tap **Share → Add to Home Screen**.
3. Open it from the home screen and join with your code, the same way as on Android.

Changes now show up on your other devices within a second or two. The label under "My tasks" shows the sync status, and you can tap it any time to see your code again.

---

## Good to know

- **Keep your sync code private.** Anyone who has it can see and edit your list.
- **Lost the code?** Open the app on any device that's still synced and tap the sync label to see it.
- **Updating the app:** change the files on GitHub (open a file → pencil icon → commit). The app picks up the new version the next time it opens with internet.
- **Testing without sync:** if `config.js` still says `null`, the app works on a single device and saves tasks only there.

## What's in this folder

| File | What it does |
|---|---|
| `index.html` | The whole app: the screens, the styles and the logic |
| `config.js` | Your Firebase settings (Step 2) |
| `firestore.rules` | Database security rules (Step 4) |
| `sw.js` | Service worker, which lets the app open offline |
| `manifest.webmanifest` | The app's name, icon and colors, so it can be installed |
| `*.png` | App icons |
