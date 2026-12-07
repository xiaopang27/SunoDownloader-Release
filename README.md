# SunoDownloader

Download your Suno AI-generated songs as **MP3, WAV, FLAC, or M4A** with embedded metadata, cover art, and lyrics.

> **Download:** Get the latest Windows Installer (`SunoDownloader_Setup_v1.0.0.exe`) or Portable EXE (`suno.exe`) from the [Releases](https://github.com/xiaopang27/SunoDownloader-Release/releases/latest) page.

---

## How to Get & Use Your Suno Cookie (`__session`)

Guest mode works for many public song links, but adding your Suno `__session` cookie is recommended — and **required** for:
- Private or unlisted tracks
- Your personal library or liked songs
- Workspace links (`https://suno.com/create?wid=...`)

### Step 1: Copy your `__session` cookie from your browser

1. Open [https://suno.com](https://suno.com) in Chrome, Edge, or Brave and **sign in** to your account.
2. Press **`F12`** (or right-click anywhere on the page → **Inspect**) to open **Developer Tools**.
3. Click the **Application** tab at the top (if you don't see it, click `>>` to reveal more tabs; in Firefox, use the **Storage** tab).
4. In the left sidebar, expand **Cookies** → select **`https://suno.com`**.
5. Find the row named **`__session`** in the cookie list.
6. Click it and copy its full **Value** (it usually starts with `eyJ...`).

### Step 2: Paste it into SunoDownloader

1. Launch **SunoDownloader**.
2. Open **Settings** from the left sidebar.
3. Under **Suno Account Authentication**, paste the copied value into **`Paste Suno __session token here...`**.
4. Click **⚡ Test Token** — you should see **`✔ Token is VALID!`**
5. Save your settings. The status badge at the top right will show **Signed in to Suno**.

### Notes & Troubleshooting

- **Cookie expired (`401` / `403`):** Suno session cookies expire periodically. If you see *"Token is INVALID or EXPIRED"*, refresh `suno.com` in your browser, copy the new `__session` value, and paste it into Settings again.
- **Keep it private:** Your `__session` cookie is tied to your Suno account. Do not share it publicly.

---

Developed by **Stra** ([Telegram](https://t.me/nsocheatra))