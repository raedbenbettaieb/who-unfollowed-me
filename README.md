# Who Unfollowed Me? 👀

Find out who you follow on Instagram that **doesn't follow you back**, using the official data file Instagram gives you.

- ✅ No login, no password, no Instagram API
- ✅ 100% private: your files are read **inside your browser** and are never uploaded anywhere
- ✅ Direct link to every profile, so you can unfollow in one click
- ✅ Works with both the **HTML** and **JSON** export formats

---

## 🚀 Use it

**Online:** open the live page → https://raedbenbettaieb-cyber.github.io/who-unfollowed-me/

**Offline:** download this repo (green **Code** button → **Download ZIP**), unzip it, and double-click `index.html`.

Then:

1. Drop your **followers** file in the left box.
2. Drop your **following** file in the right box.
3. Click **See who?**

You get:
- **Don't follow you back**: people you follow who don't follow you
- **You don't follow back**: people who follow you that you don't follow
- A search box, and a **Copy list** button to copy all the profile links

---

## 📥 How to get your two files from Instagram

Instagram takes from a few minutes up to a few hours to prepare the file. You only need the **Followers and following** part, so it's small and fast.

### On the app (phone)

1. Open Instagram → your **profile** → **☰ menu** (top right).
2. Tap **Accounts Center**.
3. Tap **Your information and permissions** → **Export your information** (it may be called **Download your information**).
4. Tap **Create export** → choose your **Instagram account** → **Export to device**.
5. Tap **Customize information**, **uncheck everything**, then check only **Followers and following** (under *Connections*). Tap **Save**.
6. Set:
   - **Date range:** `All time` ⚠️ important, otherwise you'll only get people from the last year
   - **Format:** `HTML` or `JSON` (both work)
   - **Media quality:** any (doesn't matter)
7. Tap **Start export** and enter your password if asked.
8. Wait for the email / notification "Your information is ready", go back to the same page and tap **Download**.

### On a computer

Go to **[accountscenter.instagram.com/info_and_permissions](https://accountscenter.instagram.com/info_and_permissions/)** → **Export your information** and follow the same steps from step 4.

### Find the two files

1. **Unzip** the downloaded `.zip` file.
2. Open the folder: `connections` → `followers_and_following`
3. The two files you need are:

| Box on the page | File |
|---|---|
| **Followers** | `followers_1.html` (or `.json`) |
| **Following** | `following.html` (or `.json`) |

> If you have many followers you may see `followers_1`, `followers_2`, …: select **all of them** together and drop them in the Followers box.

---

## 🔒 Privacy

This is a single static HTML page with no server, no tracking and no external scripts. Your files never leave your computer. You can check this yourself: the full code is in [`index.html`](index.html).

**Never share your export files with anyone**: they contain your personal data.

---

## 🛠️ Tech

Plain HTML, CSS and JavaScript, with no frameworks and no build step. The page parses Instagram's export with `DOMParser` / `JSON.parse`, extracts usernames from the profile links, and compares the two lists.

## ⚠️ Notes

- Accounts that were deleted (`__deleted__…`) are hidden from the results.
- The results are only as fresh as your export. Request a new one to update.
- Not affiliated with Instagram or Meta.
