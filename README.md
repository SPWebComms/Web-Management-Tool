# Publishing Desk

A planning desk for a web publishing schedule. It works in any modern browser, installs to a phone or computer home screen, and keeps working offline.

All data is saved in the browser on each device. Nothing is sent to a server, and each person who installs the app has their own separate desk.

## Put it online for free with GitHub Pages

1. Create a free account at github.com if you don't have one.
2. Click the **+** at the top right and choose **New repository**. Name it `publishing-desk`, set it to **Public**, and click **Create repository**.
3. On the new repository's page, click **uploading an existing file**. Drag in every file from this folder. Click **Commit changes**.
4. Open **Settings**, then **Pages** in the left column. Under **Branch**, choose `main` and `/ (root)`, and click **Save**.
5. Wait a minute or two and refresh the Pages screen. It shows the address of the app, which looks like `https://your-username.github.io/publishing-desk/`.

Send that address to anyone who should have the app.

## Install it

- **iPhone or iPad:** Open the address in Safari, tap the Share button, then **Add to Home Screen**.
- **Android:** Open the address in Chrome, then tap **Install** in the app's header or **Add to Home screen** in Chrome's menu.
- **Mac or Windows:** Open the address in Chrome or Edge and click **Install** in the app's header, or the install icon at the right end of the address bar. In Safari on a Mac, choose **File > Add to Dock**.

## Keep your data safe

The desk lives in the browser that holds it. Clearing that browser's website data deletes the desk. On an iPhone, the installed app and Safari keep separate copies.

- Use **Back up** at the bottom of any page now and then. It downloads a `.json` file.
- To move a desk to another device or browser, back it up on the first one and use **Restore** on the second.

## Update the app

Upload the changed `index.html` to the repository the same way as before. Then open `sw.js`, change `desk-v1` to `desk-v2` (and so on for later updates), and upload it too. Installed copies pick up the change the next time they open with an internet connection. Updating the app does not touch anyone's saved data.
