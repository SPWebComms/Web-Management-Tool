# SP Web Management Desk

A shared planning desk for the web publishing schedule: stories, videos, events, site placements, boards and notes. Everyone on the access list sees the same data, and changes appear for others as they are made.

The app is hosted on GitHub Pages at https://spwebcomms.github.io/Web-Management-Tool/ and stores its data in the Firebase project **SP Publishing Desk**, owned by spwebmanagementteam@gmail.com.

## Giving a coworker access

1. Sign in to the desk as an administrator and click **Manage access** at the bottom of any page.
2. Add the coworker's email address.
3. Send them the desk's web address. They choose **Create an account**, use that same email address, and confirm it from the email Firebase sends. The confirmation email can land in spam or be held by a work mail filter.

## Installing it

- **iPhone or iPad:** Open the address in Safari, tap Share, then **Add to Home Screen**.
- **Android:** Open it in Chrome and tap **Install** in the app's header or **Add to Home screen** in Chrome's menu.
- **Mac or Windows:** Open it in Chrome or Edge and click **Install** in the app's header.

## Files

- `index.html` is the whole app.
- `sw.js` lets the app open quickly and offline. Change `VERSION` in it whenever `index.html` changes.
- `firestore.rules` is a copy of the database access rules. The live rules are edited in the Firebase console under Firestore Database, Rules. Changing this file alone does not change them.

## Backups

Anyone can download a backup from the bottom of any page. Administrators can import a backup file, which adds its items to the shared desk.
