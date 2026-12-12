MOVIES — setup
1. Visit https://console.firebase.google.com/ and create a project. You (the person setting up the app) need a Google account, but app users do not need accounts.
2. In Build > Realtime Database, create a database in locked mode. Copy its database URL (https://...firebaseio.com or https://...firebasedatabase.app).
3. In the database Rules tab, replace the rules with the contents of firebase-rules.json and publish. This deliberately allows anyone with the database URL to read and change the movie list. Use a dedicated project; do not store private data there.
4. Edit config.js and paste the database URL between the quotes. Save.
5. Extract the ZIP and upload the files directly to the root of your GitHub repository. In Settings > Pages, choose Deploy from a branch, main, / (root), Save.
6. Open the resulting GitHub Pages URL on both phones. In Chrome choose Add to Home screen or Install app. Both phones use the same list. Changes are checked about every two seconds while the app is open.
Usage: Add a title; drag the dotted handle to reorder within watched or unwatched entries; tap the checkbox to mark watched and move to the bottom; swipe left on a watched title to delete it. Tap a checked checkbox to restore it. There are 100 total spaces. No counter.
Without a database URL, the app works locally only. With a database URL, internet access is required to make changes; the last loaded list remains available offline. Configure the database before adding titles: local-only titles are not automatically imported into the shared list.
