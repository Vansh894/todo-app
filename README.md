# ✅ Daily To-Do App

A simple daily task manager — no npm install, no dependencies, just Node.js!

---

## 🚀 How to Run (3 easy steps)

**Step 1 — Make sure you have Node.js v22:**
```
node --version
```
You should see something like `v22.x.x` — great, you're good!

---

**Step 2 — Start the server:**
```
node server.js
```

You'll see this message:
```
  ✅  To-Do App is running!

  👉  Open your browser and go to:  http://localhost:3000

  Press Ctrl + C to stop the server.
```

---

**Step 3 — Open your browser and go to:**
```
http://localhost:3000
```

That's it! 🎉

---

## 📁 Files in this folder

| File          | What it does                                      |
|---------------|---------------------------------------------------|
| `server.js`   | The Node.js server (run this!)                    |
| `index.html`  | The app's web page (opened automatically)         |
| `tasks.json`  | Your saved tasks (created automatically on first use) |
| `README.md`   | This guide                                        |

---

## ✨ Features

- ➕ **Add tasks** — type and press Enter or click "+ Add"
- ✅ **Complete tasks** — click the circle to mark done
- ↩️  **Undo** — click the circle again to move back to Pending
- ✏️  **Edit tasks** — click the pencil icon on any task
- 🗑️  **Delete tasks** — click the trash icon
- 📅 **Timestamps** — see when each task was added and completed
- 💾 **Auto-save** — tasks are saved to `tasks.json` automatically
- 📊 **Progress bar** — shows your completion percentage at the top

---

## ❓ Common questions

**Q: I see "address already in use" error**
> Another program is using port 3000. Edit `server.js` and change `const PORT = 3000` to `const PORT = 3001`, then try again.

**Q: Where are my tasks saved?**
> In a file called `tasks.json` in the same folder. You can back it up or delete it to start fresh.

**Q: How do I stop the server?**
> Press `Ctrl + C` in the terminal.
