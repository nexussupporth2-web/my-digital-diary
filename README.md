# My Smart Diary v1.30 (simple version)

A simple personal diary for your phone. Data stays on your phone (in the browser) and the app installs to the home screen.

## How to use
Tap the ❓ button at the top right of the app (next to ☁️) to see this guide inside the app at any time.

### 📅 Calendar (home page)
- Tap ‹ › to change the month. Tap any date to open that day's diary.
- Orange box = festival / holiday. Small blue square = bank holiday (also every 2nd and 4th Saturday). Red = Sunday.
- A small dot under a date means you wrote something that day.

### 📝 Diary
- Just type. It saves by itself ("Saved ✓").
- To format: select words, then tap B (bold), I (italic), S (strike) or a code button. The buttons are on the left of the box and also pop up under selected text.
- • and 1. start a list; press Enter on an empty item to stop it. “ adds a quote.
- 📷 Photo: take a photo with the camera or choose from the gallery. 🎤 Voice note: record your voice.
- On a festival or bank-holiday date, the diary starts with that day's details.

### 💰 Payments
- Fill name, mobile, amount, due date, notes and tap Add payment.
- Each payment has Call, WhatsApp, Edit, Mark Paid / Unpaid and Delete.

### ⏰ Reminders
- Fill title, type, date, time and notes and tap Add reminder.
- Daily, Weekly, Monthly and Yearly repeat by themselves until you delete them. Custom rings once. Birthday and Anniversary come every year.
- Each reminder has Edit and Delete.

### 🗒️ Notes
- Save details like bank account numbers: Heading (party name), Type (e.g. account number) and Details.
- Use the Heading / Type filters and the search box to find a note fast.
- Each note has WhatsApp (send just that note), Edit and Delete.

### 🟢 Sharing on WhatsApp
- The green button at the bottom of each page shares that page. Your name and number are added at the end ("Sent by - …").

### ☁️ Backup (top right)
- Tap ☁️ to make one backup file of everything, then choose Drive in the share menu and save it.
- New phone or after clearing Chrome: on the registration page tap "Restore from backup" and pick the latest backup file.

## What's inside
- First open: register with your name and 10-digit mobile number.
- Home page is the Calendar. On every open a greeting (Good morning / afternoon / evening) shows today's reminders, payments due today and overdue payments.
- 5 tabs at the bottom: Calendar, Diary, Payments, Reminders, Notes.
- Diary: write, add photos (camera or gallery), record a voice note. Saves by itself.
- Calendar: tap any date to open that day's diary.
- Payments, Reminders and Notes: add, edit, delete (payments can also be marked paid / unpaid).
- Diary sharing sends the text with all photos and voice notes. Each photo has its upload time stamped on it, and the message lists when the text was written and when each file was added.
- Every page has one green "Share on WhatsApp" button. Every shared message ends with "— Sent by - name (mobile number)".

## Publish on GitHub Pages
1. Upload all files in this folder to the root of your repository (replace the old ones).
2. Settings, then Pages: "Deploy from a branch", `main`, `/ (root)`, Save.
3. Open `https://<your-username>.github.io/<repo-name>/` in Chrome on Android and choose Add to Home screen.

- Every page shows "App created by - Bakhsis Singh Dhaliwal 7888532858" at the bottom; the version number is shown above it on every page.
- To change the version number, edit APP_VERSION near the top of the script in index.html (shown on the registration page).

## Text tools (v1.15 – v1.18)
- The diary box shows real formatting: bold, italic, strike, monospace and code. Behind the scenes it is kept as WhatsApp text (*bold* _italic_ ~strike~ ```mono``` `code`), so it looks the same in WhatsApp.
- Format buttons sit in a column down the left side of the diary box: Bold, Italic, Strike, Monospace, Code, Bullet (- ), Numbered (1. ), Quote (> ).
- When you select text, the same buttons also pop up just below the selection (Android's Cut / Copy / Paste bar stays above it).
- Select text and tap a button to format it; tap again to remove. With nothing selected, tap, type, and tap again to stop.
- Lists continue by themselves: after Enter, 1. becomes 2., and - , > repeat. Press Enter on an empty item to stop the list.

## Photos (v1.15)
- Tapping Photo asks: Take photo with camera, or Choose from gallery (you can pick several at once).

## Backup to Google Drive (v1.11, no keys needed)
- Tap the cloud button (Sync to Drive) at the top right. One .txt file with your whole history is made (text, photos, voice notes, payments, reminders, notes, name and number).
- In the share menu pick Drive, choose your "My Smart Diary" folder and Save.
- New phone or after clearing Chrome: on the registration page tap "Restore from backup" and pick the latest backup file from Drive.

## Notes (v1.12, v1.22)
- Each note has a Heading (e.g. party name), a Type (e.g. account number) and Details (several lines).
- Filters: Heading and Type dropdowns plus a search box (searches details too), like Excel filters.
- Pick an existing Heading/Type or type a new one to add it. The filter lists show only names used in your notes.
- Each note has its own WhatsApp, Edit and Delete buttons. The big green WhatsApp button shares all notes currently shown.

## Payments and Reminders (v1.19 – v1.21)
- Every entry has an Edit button. Editing a reminder's date or time makes it alert again at the new time.
- The Notes box in both is multi-line; line breaks are kept on screen and in WhatsApp.
- Reminder types: Daily, Weekly, Monthly, Yearly (repeat by themselves until deleted), Custom (one time only), Birthday and Anniversary (every year, with 🎂 / 💐 icons).

## Calendar marks (v1.24 – v1.27)
- 2027 Sikh, Hindu festivals and holidays (Punjab list) show as light orange date boxes.
- Bank holidays show a small blue square in the corner, including the 2nd and 4th Saturday of every month (all years).
- All Sundays are shown in red.
- Opening a festival or bank-holiday date in the Diary starts that day's entry with a bold line, e.g. "🎉 Diwali · 🏦 Bank holiday". It is saved once you type and is shared to WhatsApp.

## Help button (v1.30)
- ❓ button at the top right, next to ☁️, opens the "How to use" guide inside the app.
