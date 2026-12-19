# Learning Cards

A flashcard app that runs in the browser, installs to the home screen like a real app, and works with no internet.
No account, no server, no monthly bill. Your cards stay on your own device.

## What's inside

```
app/                 the app itself (this is what you put online)
  index.html         the whole app: screens, styles and logic
  sw.js              makes it work offline
  manifest.webmanifest  name and icon for "Add to Home Screen"
  icons/             app icons
samples/             example files to see the import format
  example-deck.csv
  example-deck.json
  blank-template.csv
README.md            this file
LICENSE.txt          what you can and can't do with it
```

## What it does

- **Review** with spaced repetition. You see a card, think of the answer, tap, then pick Again, Hard, Good or Easy. Cards you know come back less often. Cards you miss come back sooner.
- **Quiz** any deck with 4 choices per question. It's practice only, so it doesn't change your review schedule.
- **Decks** with colours, search across every card, and a daily limit on new cards.
- **Import** from CSV (Google Sheets, Excel, Numbers) or JSON, from a file or pasted text.
- **Export** a deck as CSV or JSON, or back up everything to one file.
- **Light and dark mode**, undo for a mis-tap, and keyboard shortcuts on a computer (Space to show, 1 to 4 to rate).
- Cards can hold `inline code`, code blocks between ``` lines, and **bold** text.

Works on iPhone (iOS 15 and later), Android, iPad, Mac and Windows, in Safari, Chrome, Edge and Firefox.

## Put it online (free)

You need any static hosting. Two easy ones:

**GitHub Pages**
1. Make a new public repository on github.com.
2. Click "uploading an existing file", and drag in everything inside the `app` folder (the files and the `icons` folder).
3. Commit, then open Settings, Pages. Set Source to "Deploy from a branch", branch `main`, folder `/ (root)`, and Save.
4. After a minute or two your app is at `https://YOUR-USERNAME.github.io/REPO-NAME/`.

**Netlify Drop**
1. Go to app.netlify.com/drop.
2. Drag the `app` folder onto the page. You get a link straight away.

Then open the link on your phone and add it to the home screen:
- **iPhone:** in Safari, tap Share, then Add to Home Screen.
- **Android:** in Chrome, tap the menu, then Install app (or Add to Home screen).

Open it once with internet so it can save itself for offline use.

## Make it yours

Open `app/index.html` in any text editor. Near the top of the script you'll find:

```js
var CONFIG = {
  appName: 'Learning Cards',
  tagline: 'Study anything, a few minutes at a time.',
  supportUrl: '',
  supportLabel: 'Get help',
  storageKey: 'lcards_v1',
  loadSamples: true
};
```

- Change `appName` and `tagline` to your own.
- Also change the name in three more places: the `<title>` line, the `apple-mobile-web-app-title` line (the short name under the iPhone icon), and `name` / `short_name` in `manifest.webmanifest`.
- Put your own icons in `app/icons/` with the same file names and sizes (180, 192, 512 and a 512 "maskable" one with extra space around the logo).
- Set `loadSamples: false` if you don't want the sample decks on first open.
- To change the main colour, search for `--blue:` in the styles. There's one for light mode and one for dark mode.

**After any change**, open `sw.js` and bump the version (for example `v1.0.0` to `v1.0.1`). That tells phones to fetch the new copy. On a phone, close the app fully and open it twice to see the update.

## CSV format

One card per row. The first row names the columns:

| Column | Needed? | What it's for |
|---|---|---|
| front | yes | The question. Also accepted: question, term, prompt |
| back | yes | The answer. Also accepted: answer, definition, meaning |
| note | no | Extra explanation shown with the answer. Also: hint, explanation |
| tags | no | Any words you like |
| deck | no | Fill several decks from one file. Also: topic, category |

If there's no header row, the first column is the front and the second is the back.
Commas, semicolons and tabs all work as separators. Put a cell in "double quotes" if it has a comma or a line break inside.

**Google Sheets:** File, Download, Comma-separated values (.csv).
**Excel:** Save As, CSV UTF-8.

Importing the same card twice into the same deck skips the copy.

## How the review schedule works

It's a light version of the SM-2 method, counted in days:

- **Again:** the card comes back later in the same session.
- **Hard / Good / Easy** on a new card: back in 1, 2 or 4 days.
- After that, each Good multiplies the gap by the card's ease (starting at 2.5), so 2, 5, 13, 33 days and so on. Hard grows it slowly and lowers the ease. Easy grows it faster and raises the ease.
- Missing a card you knew lowers its ease and starts it over.

The interval each button will give is shown on the button.

## Where the data lives

Everything is saved in the browser's local storage on that device. Nothing is sent anywhere.
That also means:
- Each device keeps its own cards. Use Back up and Import to move them.
- Clearing Safari or Chrome website data erases the cards. Back up now and then.

## Changing the code

It's plain HTML, CSS and JavaScript in one file, with no build step. The script is written in older-style JavaScript on purpose so it runs on older iPhones (iOS 15). If you add code, test on an older Safari, or avoid features that came after Safari 15.0, like `Array.at()`, `structuredClone`, `crypto.randomUUID()`, the `<dialog>` element and CSS `:has()`.

Version 1.0.0
