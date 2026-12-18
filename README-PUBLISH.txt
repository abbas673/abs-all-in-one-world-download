ABS ALL-IN-ONE WORLD — FINAL WEBSITE PACKAGE

Files:
- index.html: Premium responsive landing page.

Publish:
1. Extract this ZIP.
2. Replace ONLY index.html in the root of the public repository:
   https://github.com/abbas673/abs-all-in-one-world-download
3. Keep the repository name, main branch, and GitHub Pages root deployment unchanged.
4. Wait for the Pages deployment to finish, then open:
   https://abbas673.github.io/abs-all-in-one-world-download/

Download behavior:
- The page checks the public GitHub latest-release API.
- It selects the first APK asset from the latest release and points the download button to that asset.
- If the API is unavailable or no APK is found, the button opens the latest release page as a fallback.
- Publish each new APK as an asset in a GitHub Release in this same public repository.

Important limitations:
- This page cannot send push notifications to people who installed the Android app. That requires Android app changes and a push-notification service such as Firebase Cloud Messaging, plus user notification permission.
- A website download does not silently update an already-installed Android app. The user must install the new compatible APK.
- Updates generally require the same application ID and the same signing key as the installed app. Keep the signing key secure; do not share it in chat or commit it to a public repository. Ask a parent/guardian or authorized adult to help manage signing credentials.
- GitHub latest-release lookup needs an internet connection.
