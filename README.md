## 📚 **Nightfall Books**

<p align="center">
  <a href="https://github.com/GathusHQ/nightfall-books/releases"><img src="https://img.shields.io/github/downloads/GathusHQ/nightfall-books/v1.0/total?style=for-the-badge&color=blue" /></a>
  <a href="https://github.com/GathusHQ/nightfall-books/releases"><img src="https://img.shields.io/github/v/release/GathusHQ/nightfall-books?style=for-the-badge&color=gold" /></a>
</p>

A quiet, private reading tracker that lives in a single file and keeps your whole library in your own browser.

👉 **Download the latest version (ZIP)**  
[https://github.com/GathusHQ/nightfall-books/releases](https://github.com/GathusHQ/nightfall-books/releases)

### ⚡ At a Glance

- **No install** — download, open, and start shelving.

- **No account** — 100% private.

- **No API keys** — book lookup uses Open Library's free public service, and it's optional.

- **No server** — runs in your browser.

- **Works offline** — your library, journal, goals, and cached covers are always there. Only looking up a new book or fetching a new cover needs the internet.

- **Browser-based** — works in any modern browser that can open a local HTML file.

---

### ✨ Features

- **Your library, beautifully shelved.** Browse a grid of covers, search by title, author, ISBN, or tag, and filter or sort however you like. Organize with tags, series, and custom shelves.

- **Easy adding.** Look a book up by ISBN, link, or title and edit the details before saving, or just enter it by hand. Lookup is optional.

- **Reading Timer.** Start a timer, pause and resume as you read, then tap **Finish & Log** to turn that time into a journal entry.

- **Reading Now and Journal.** See your current reads with progress and a pace estimate, and keep a timeline of every session, with pages, minutes, and notes.

- **Yearly goal.** Set a target and watch the progress ring fill as you finish books.

- **Want to Read and Quotes.** Keep a wishlist for later and save the passages you don't want to forget.

- **Four themes and an opening screen** that splits open when you start a new session. You can turn the opening screen off in Settings.

- **Backup and restore.** Export your whole library, covers and settings included, to one JSON file and bring it back on any machine.

---

### 📁 Folder Structure

The download contains the following files:

```
Nightfall Books/
├── index.html   ← Main dashboard
├── README.md
└── LICENSE.md
```

---

### 🎨 Themes

Nightfall Books includes four dark palettes. Switch between them anytime in **Settings**.

- **Midnight Rose** (default)

- **Dark Romance**

- **Gothic Lavender**

- **Burgundy Moon**

Your choice is saved in your browser, and the opening screen follows it.

---

## Screenshots

A look around Nightfall Books.

### Reading Dashboard

![Nightfall Books reading dashboard](https://raw.githubusercontent.com/GathusHQ/nightfall-books/main/screenshots/nightfall-books2.png)

### My Library

![Nightfall Books library](https://raw.githubusercontent.com/GathusHQ/nightfall-books/main/screenshots/nightfall-books6.png)

### Reading Now

![Nightfall Books reading now](https://raw.githubusercontent.com/GathusHQ/nightfall-books/main/screenshots/nightfall-books7.png)

### Reading Timer

![Nightfall Books reading timer](https://raw.githubusercontent.com/GathusHQ/nightfall-books/main/screenshots/nightfall-books8.png)

### Want to Read

![Nightfall Books want to read list](https://raw.githubusercontent.com/GathusHQ/nightfall-books/main/screenshots/nightfall-books10.png)

### Reading Goals

![Nightfall Books reading goals](https://raw.githubusercontent.com/GathusHQ/nightfall-books/main/screenshots/nightfall-books11.png)

### Settings

![Nightfall Books settings](https://raw.githubusercontent.com/GathusHQ/nightfall-books/main/screenshots/nightfall-books13.png)

---

### 🚀 Installation (2 minutes)

It only takes a moment:

1. Unzip the download.

2. Open **index.html** in your web browser.

3. Add your first book. Bookmark the page or pin the tab so it's always close at hand.

**That's it!** No installer, no sign-up, and nothing to configure.

---

### 🔍 Want to see what it does?

Nightfall Books is a single, readable HTML file. If you'd like to look before you open it, unzip the download and open **index.html** in any text editor. All of it is right there.

Your library stays in your browser. The only addresses the app ever contacts are Open Library (`openlibrary.org` and `covers.openlibrary.org`), and only when you look up a book or fetch a cover. If you paste in a cover image link of your own, that image loads from wherever the link points.

Book information and cover images come from [Open Library](https://openlibrary.org). Nightfall Books isn't affiliated with Open Library.

---

### 📖 Using Nightfall Books

- **Dashboard** — a snapshot of your reading life. Use **Add a Book** to start.

- **My Library** — browse, search, and filter every book you own or have read.

- **Reading Now** — see your current reads, update progress, and open the **Reading Timer**.

- **Reading Journal** — look back through the sessions you've logged, or log a new one.

- **Want to Read** — keep your wishlist, and start a book when you're ready.

- **Reading Goals** — set your yearly goal and watch the ring fill.

- **Quotes** — save the lines you want to remember.

- **Settings & Data** — change your theme, opening screen, and books per page, and back up or restore your library.

To add a book, choose **Add a Book**, then enter an ISBN, a book page link, or a title. Pick the right match, adjust any details, and save. If a lookup doesn't find it, you can fill in the details yourself.

---

### 💾 Your Data and Backups

Everything you add is stored locally in your browser. Nothing is uploaded anywhere.

That also means:

- Clearing your browser data erases your library.

- Your data belongs to the browser you use. If you open Nightfall Books in a different browser or on a different device, it will start out empty.

- In some browsers, your data is also tied to where the file is saved. Keep index.html in one place, or export a backup before moving or renaming it.

**To back up:** go to **Settings & Data**, then choose **Export complete backup**. This saves a file named like nightfall-books-backup-2026-11-29_19-21.json. It includes your books, sessions, quotes, cached covers, and settings.

**To restore:** go to **Settings & Data**, choose **Restore from backup**, and select a backup file. Restoring replaces the data currently stored in that browser, so the app asks you to confirm first. It also checks the backup before changing anything, and if something goes wrong partway, your existing data is put back.

A good habit: export a backup whenever you finish a book, and before any browser update.

---

### 🛠️ Customizing

You can change these in **Settings & Data**, no editing required:

- Theme

- Whether the opening screen appears

- How many books show on each page of My Library

- Your yearly reading goal, which you set on the Reading Goals page

---

### 🔧 Troubleshooting

- **My library is gone.** → You may have opened Nightfall Books in a different browser, on a different device, or from a different file location, or browser data was cleared. Restore from a backup with **Restore from backup**.

- **Book lookup finds nothing or fails.** → Lookup needs an internet connection, and Open Library doesn't have every edition. You can always add the book by hand.

- **A cover is missing when I'm offline.** → Covers are saved in your browser after they've loaded once while you're online. A book whose cover never loaded shows a placeholder until it's fetched.

- **Restore failed.** → Make sure the file is a Nightfall Books backup. Backups from other Nightfall apps, such as Nightfall Planner, are rejected, and so are damaged files. Nothing is changed when a backup is rejected.

- **The opening screen isn't showing.** → It only shows once per browser session, and you can turn it off in Settings. Open the page in a new tab to see it again.

- **My changes aren't being saved.** → Your browser may be blocking local storage, which can happen in some private or incognito windows. Use a normal browser window instead.

---

### 🎉 Enjoy!

Nightfall Books was built to be a calm, private place for the books you've read, the ones you're reading, and the ones still waiting.

Open it, add a book, and let the evening settle in. 🌙

---

### 📄 License

Released under the **MIT License**. See the LICENSE.md file for details.

---

### ⚠️ Disclaimer

Nightfall Books is provided free of charge and “as is,” without warranty of any kind, express or implied. All data is stored only in your browser. It can be lost if you clear browsing data, switch devices/browsers, move or rename the file, or encounter a browser/system issue. Regular backups are strongly recommended.

Book information and covers come from Open Library and may be incomplete or inaccurate.

To the fullest extent permitted by law, the author is not liable for any data loss, damages, or other issues arising from the use (or inability to use) this software. There is no obligation to provide support, updates, or fixes.

See the LICENSE.md file for full terms.
