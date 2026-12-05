# My Smart Diary v1.12 (simple version)

A simple personal diary for your phone. Data stays on your phone (in the browser) and the app installs to the home screen.

## What's inside
- First open: register with your name and 10-digit mobile number.
- On every open: a greeting (Good morning / afternoon / evening) with today's reminders, payments due today and overdue payments.
- 5 tabs at the bottom: Diary, Calendar, Payments, Reminders, Notes.
- Diary: write, add a photo, record a voice note. Saves by itself.
- Calendar: tap any date to open that day's diary.
- Payments and Reminders: add, mark paid, delete.
- Diary sharing sends the text with all photos and voice notes. Each photo has its upload time stamped on it, and the message lists when the text was written and when each file was added.
- Every page has one green "Share on WhatsApp" button. Your name and mobile number are added at the end of every shared message.

## Publish on GitHub Pages
1. Upload all files in this folder to the root of your repository (replace the old ones).
2. Settings, then Pages: "Deploy from a branch", `main`, `/ (root)`, Save.
3. Open `https://<your-username>.github.io/<repo-name>/` in Chrome on Android and choose Add to Home screen.

- Every page shows "App created by - Bakhsis Singh Dhaliwal 7888532858" at the bottom; the version number is shown above it on every page.
- To change the version number, edit APP_VERSION near the top of the script in index.html (shown on the registration page).

## Text tools (v1.10)
- Row of buttons above the diary box: Bold *text*, Italic _text_, Strike ~text~, Monospace ```text```, Code `text`, Bullet (- ), Numbered (1. ), Quote (> ).
- Select text and tap a button to wrap it; tap again to remove. With nothing selected, the symbols are added and you type inside them.
- Lists continue by themselves: after Enter, 1. becomes 2., and - , * , #. , *. , > repeat. Press Enter on an empty item to stop the list.

## Backup to Google Drive (v1.11, no keys needed)
- Tap the cloud button (Sync to Drive) at the top right. One file with your whole history is made (text, photos, voice notes, payments, reminders, name and number).
- In the share menu pick Drive, choose your "My Smart Diary" folder and Save.
- New phone or after clearing Chrome: on the registration page tap "Restore from backup" and pick the latest backup file from Drive.

## Notes (v1.12)
- Each note has a Heading (e.g. party name), a Type (e.g. account number) and Details.
- Filters: Heading and Type dropdowns plus a search box (searches details too), like Excel filters.
- Pick an existing Heading/Type or type a new one to add it. The pencil next to each filter adds, renames (updates all notes) or deletes names.
- Green WhatsApp button shares the notes currently shown.
