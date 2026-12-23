# 📖 PawMuse Complete Installation & User Guide

[简体中文](USER_GUIDE.md) · **English** · [Back to Home](../README.en.md)

> **UI Language Tip**: The PawMuse app interface is currently in Simplified Chinese with clear emoji/icon indicators. Below, each Chinese button label is shown in parentheses so English-speaking users can navigate every feature effortlessly.

---

## 1. Three Ways to Run PawMuse

### Option A: Zero-Install Web App (Instant 3-Second Try)
1. Open **[https://pawmuse.feixucoffee.xyz](https://pawmuse.feixucoffee.xyz)** in Chrome, Edge, or Safari.
2. Move your cursor across the 3D Shiba Inu on the hero stage, then click **「立刻免费领养」 (Adopt Free Now)** to enter the Studio.

### Option B: macOS Desktop App (Apple Silicon M1–M4)
1. Download `PawMuse-macOS-arm64.dmg` from **[GitHub Releases](https://github.com/ConnorAILaurent/PawMuse/releases/latest)**.
2. Open the `.dmg` and drag `PawMuse.app` into your `Applications` folder.
3. **First-Launch Guide**:
   - If macOS shows a security prompt, open **System Settings → Privacy & Security** and click **Open Anyway**.
   - If macOS reports the app is "damaged", clear the quarantine attribute in Terminal:
     ```bash
     xattr -cr /Applications/PawMuse.app
     ```
4. **Global Sync & Persistent Desktop Mode**: Enable `PawMuse` under **System Settings → Privacy & Security → Accessibility / Input Monitoring** so your pet reacts while typing in any app (0 bytes of typed text collected). Minimizing (`-`) or closing (`×`) the Studio window pins your pet permanently to the bottom-right corner across all macOS Spaces, and the **top Menu Bar (`爪语`) icon** lets you switch modes or quit anytime.

### Option C: Windows Desktop App (Windows 10 / 11 x64)
1. Download `PawMuse-Windows-x64-setup.exe` from **[GitHub Releases](https://github.com/ConnorAILaurent/PawMuse/releases/latest)**.
2. **First-Launch SmartScreen Guide**:
   - If Windows Defender SmartScreen pops up, click **More info** → **Run anyway**.
3. Complete the NSIS installer wizard and launch PawMuse. Minimizing or closing the Studio window pins your pet on the desktop, and the Windows System Tray icon gives instant access to modes and settings.

> **Optional SHA-256 Verification**: Compare your download against **[SHA256SUMS.txt](https://github.com/ConnorAILaurent/PawMuse/releases/download/v2.0.5/SHA256SUMS.txt)**:
> - macOS: `shasum -a 256 PawMuse-macOS-arm64.dmg`
> - Windows (PowerShell): `Get-FileHash PawMuse-Windows-x64-setup.exe -Algorithm SHA256`

---

## 2. Quick Walkthrough of All 6 Feature Pillars

### 01 · AI Frontier Morning Brief & Vector PDF
- Open **「AI 工坊与模型」 (AI Studio)** on the left sidebar or click the envelope carried by the blue-capped Courier Shiba.
- Click **「15 分钟微行动拆解」 (15-Min Micro-Action Plan)** on any headline to turn AI news into a concrete checklist.
- Click **「保存真实中文 PDF」 (Export Vector PDF)** (`0` AI credits) to download a clean vector PDF copy.

### 02 · Focus, Yamaha C5 Piano Duet & 4 Rhythm Reminders
- **Four-Hand Piano Duet & Concert Stage Mode (`Alt+Shift+P`)**: Enable *Für Elise* (`致爱丽丝`) or other repertoire tracks in the sound/music bar for live Yamaha C5 concert grand harmonies as you type. Click **「🎬 伴奏舱」 (Concert Stage)** (or press `Alt+Shift+P`, `Esc` to exit) for a distraction-free Obsidian Dark / Warm Ivory focus stage.
- **4 Honest Desktop Reminders** *(no external calendar snooping)*:
  1. Top bar **「爪爪递信 → 定时设置」 (Letter Delivery → Schedule)**: Configure daily/weekly/monthly delivery times and birthday greetings.
  2. **Hydration & Eye-Care Nudges**: Periodic break reminders that reward snack points when checked off.
  3. **Focus Pact (`一起写完`) & Pomodoro**: Commit to a focused writing/coding block with your pet watching attentively.
  4. **Top-Right Desk Window**: Switch between Pomodoro (`🍅`), Sticky Notes (`📝`), and Mini Sketchpad (`🎨`).

### 03 · Stress-Relief & Fun Suite
- **Physical Fortune Tube (`🎋签`)**: Click the fortune icon on the pet dock to watch your pet pull a vermilion fortune tube from behind its back, shake out a stick, and unfold a readable slip.
- **5-Combo Petting & 6-Flavor Snacks**: Click `🤚摸` 5 times rapidly for a heart-burst belly roll; click `🍖喂` to open the 6-flavor snack tray.
- **Cyber Woodfish**: Open **「⋯ 玩法」 (More Play)** → **「🪵 音律 / 木鱼」** — every keystroke pops floating `+1 Merit` / `Bug-Begone` bubbles.
- **7 Physics Toys**: Click `🧶` to select the Red Laser Dot, yarn ball, or wand and watch your 3D pet actively track and bat at your cursor.
- **20s Bug-Zapper & 0.15s Boss-Key**: In **「⋯ 玩法」**, launch **「灭Bug」** to smash lit-red keycaps in a 20-second arcade rush, or tap **「老板键」** for a `0.15s` instant stealth disguise.

### 04 · 29 Live Pets, 0.1s Photo-to-3D Clone & 31-Piece Wardrobe
- Toggle **「🧊 3D」** and **「2D」** in the top bar; 20 classic pets are free forever.
- **Real Pet Photo → 3D Clone**: Open **「真宠克隆」**, upload a photo of your real cat or dog, and PawMuse extracts fur tones and ear shape **strictly on-device via Canvas by default (`0 bytes` uploaded)** to summon your custom 3D mini-me (optional cloud 384px refinement is strictly opt-in).
- **31-Piece DIY Wardrobe**: Open **「宠物橱窗」** to mix hats, glasses, scarves, bows, and aura effects (unlockable via bond levels or optional perks).
- **Watch-Show Mode**: Switch scene mode to **「🎬 陪看剧」** — your pet lies down cozily and gazes toward the side of your screen where your video is playing.

### 05 · 2-Seat / 4-Seat Shared Cloud Dorm & Pocket Letters
1. Open **「双宠小屋 / 合租大房子」** to create a room and copy your pairing code (e.g., `PAW-XXXX`). A single `¥4.90` Team Deed unlocks permanent 4-seat sharing for all 4 roommates.
2. Friends enter the same pairing code from Web, macOS, or Windows to sync instantly via Cloudflare Workers & D1.
3. Trigger group actions (napping together, feeding treats, yarn chase, 4-pet quartet), track your 2×2 shared check-in board, read auto-logged dorm diary entries, and slip wax-sealed secret letters into your partner's pet's pocket!

### 06 · 23:00 Evening Recap & Daily Horoscope
- At your scheduled evening time (default `23:00`), the Courier Shiba delivers a warm Daily / Weekly / Monthly Recap Card showing keystroke counts, peak focus hours, mood index, and local notes — with `0 bytes` of typed content ever sent to the cloud.
- Switch tabs inside the card to view your **🔮 Daily Horoscope & Zodiac** forecast.

---

## 3. Bring Your Own Key (BYOK) & Updating

- **BYOK**: Enter your own OpenAI-compatible or Gemini API key inside **「AI 工坊与模型」** to run AI actions directly without spending cloud credits.
- **In-App Updates**: Open **「设置 → 桌面端与版本 → 检查更新」 (Settings → Desktop & Version → Check Updates)** to compare versions and jump straight to the matching OS installer. Installing over an existing version preserves your local memories, bond levels, and unlocked perks.

---

## 4. FAQ

**Q: Does PawMuse log passwords or messages I type?**
A: Never. PawMuse only reacts to keystroke timing and aggregate counts. Zero bytes of typed text are read, stored, or uploaded. See [Privacy Statement](PRIVACY.md).

**Q: I'm on an Intel Mac or Linux — can I still try PawMuse?**
A: Yes! Open the zero-install **[Web App](https://pawmuse.feixucoffee.xyz)** directly in any modern browser. Native Intel macOS and Linux desktop builds are on the roadmap.

**Q: How can I request a new pet or English UI?**
A: Open a **[Feature / Pet Request](https://github.com/ConnorAILaurent/PawMuse/issues/new/choose)** on GitHub — community upvotes directly shape our next releases!
