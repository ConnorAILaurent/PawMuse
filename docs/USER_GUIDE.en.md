# 📖 PawMuse Complete Installation & User Guide (v2.2.4)

[简体中文](USER_GUIDE.md) · **English** · [Back to Home](../README.en.md)

> **UI Language Note**: The app interface is currently in Simplified Chinese with clear icons/emoji. Chinese button labels are shown alongside English descriptions below for smooth navigation.

---

## 1. Three Ways to Run PawMuse

### Option A: Zero-Install Web App (Instant 3-Second Try)
1. Open **[https://pawmuse.feixucoffee.xyz](https://pawmuse.feixucoffee.xyz)** in Chrome, Edge, or Safari.
2. Interact with the live dual-3D showcase on the homepage, then click **「立刻网页体验」 (Try in Browser)** to enter the Studio and adopt from 25 free pets immediately.

### Option B: macOS Desktop App (Apple Silicon M1–M4)
1. Download `PawMuse-macOS-arm64.dmg` (`24.3 MB`) from **[GitHub Releases](https://github.com/ConnorAILaurent/PawMuse/releases/latest)**.
2. Open the `.dmg` and drag `PawMuse.app` into `Applications`.
3. **First-Launch Authorization**: If macOS prompts about an indie developer release, go to **System Settings → Privacy & Security**, scroll down, and click **Open Anyway**.
4. **Global Sync & Compact Floating Mode**: Enable `PawMuse` under **Accessibility / Input Monitoring** for cross-app piano duets and cursor tracking (`0 bytes` of text collected). Minimizing or clicking **Pin to Desktop** shrinks the pet into a compact `~216×184` transparent floating companion across all Spaces, with quick controls in the top Menu Bar (`爪语`).

### Option C: Windows Desktop App (Windows 10 / 11 x64)
1. Download `PawMuse-Windows-x64-setup.exe` (`22.0 MB`, embedded WebView2 bootstrapper — no Node.js or Rust needed) from **[GitHub Releases](https://github.com/ConnorAILaurent/PawMuse/releases/latest)**.
2. Complete the per-user NSIS wizard (English / Simplified Chinese). If Windows 11 Smart App Control blocks unsigned indie executables, see [WINDOWS_INSTALL_GUIDE.md](WINDOWS_INSTALL_GUIDE.md) or use the zero-install Web App.
3. Launch from Start Menu or Desktop; right-click the System Tray icon anytime to switch modes, reopen Studio, or exit.

> **Verify Downloads (SHA-256)**: Compare against **[v2.2.4 SHA256SUMS.txt](https://github.com/ConnorAILaurent/PawMuse/releases/download/v2.2.4/SHA256SUMS.txt)**
> - macOS: `shasum -a 256 PawMuse-macOS-arm64.dmg`
> - Windows (PowerShell): `Get-FileHash PawMuse-Windows-x64-setup.exe -Algorithm SHA256`

---

## 2. Walkthrough of All 6 Core Pillars

### 01 · Compact 318px Floating Control Deck, Courier Delivery & Zero-Halo Modals (v2.2.2–v2.2.4)
- **318px Apple-HIG Frosted Control Deck**: Reduces idle desktop footprint by 84% (`~216×184`), with **Auto-Hide / Manual / Always-Open** modes so invisible bounds never block clicks on underlying windows.
- **3-Letter Courier Delivery Ceremony**: Clicking **AI Morning Brief (`🌅 AI晨报`)**, **Summary Letter (`✉️ 总结信`)**, or **Daily Horoscope (`🔮 星运`)** sends a 3D Courier Shiba trotting across your desktop with a wax-sealed envelope before unfolding into a crystal-clear **zero-halo** floating card.
- **Persistent 15-Minute Mute**: One click silences all auto-bubbles and passive nudges with a `🤫 Xm` countdown pill.

### 02 · Native Neural Voice Engine & Lingjian Daily Planner
- **4 Studio-Tuned Native Neural Voices**: Switch & preview inside **System & Permissions** or **Today's Tasks**:
  - **Doubao-Style Warm Female** (macOS Siri `Linfei` / Windows `Xiaoxiao` Natural)
  - **Gemini-Live-Style Resonant Male** (macOS `Li-Mu` / Windows `Yunxi` Natural)
  - **Sweet Cozy Female** & **Late-Night Radio Male**
- **Lingjian Daily Task Planner (`📋 任务`)**: Type natural-language plans in one sentence to auto-split multiple tasks, inspect a 4-zone energy budget, and receive gentle spoken + frosted-card deadline nudges.

### 03 · Acoustic Keyboard & 47-Track Yamaha C5 Four-Hand Piano Duet
- Choose from **47 verified tracks** (Liszt *Hungarian Rhapsodies*, Chopin, anime & pop classics) across 4 play modes (**Four-Hand Duet**, **Two-Hand Solo**, **Pet Concert**, **Free Play**) plus a distraction-free **Concert Stage** (`Alt+Shift+P`, `Esc` to exit).
- Click **Keep Looping · Don't Ask Again** on track completion for permanent interruption-free background playing.

### 04 · 40 Live Pets, On-Device Photo-to-3D Clone, 74 3D Wardrobe Items & 12 Chef Dishes
- **40 Live 3D Soft-Clay & 2D Hand-Drawn Pets** (`25` free forever), plus on-device `0.1s` **Photo-to-3D Pet Cloning** (`0 bytes` uploaded by default).
- **74 Full-3D Accessories & 9 Immersion Theme Packs**, sculpted **3D Petting Hand** (with species-matched gentle animal vocalizations), and **12 3D Bear Chef Dishes** cooked and served live.
- **V1–V10 Bond Ladder**: Daily base cap `200 XP/day` (Plus `350` / Pro `500` / Ultra `800`), with bi-directional **Profile ↔ Horoscope Sync** so birthday/zodiac only needs to be entered once.

### 05 · 2–4 Person Live Three.js 3D Co-Living Room
1. Open **Shared House (`同居小屋`)** to create a room and share your pairing code (e.g., `PAW-3133`). 2 seats are free; a single `¥4.90` Team Deed permanently unlocks 4 seats for the whole group.
2. Every roommate's pet runs live in **real-time Three.js 3D** with live bond level & daily keystroke cards, cross-screen **3D petting hand / 3D bear chef feeding / 3D spinning yarn ball**, instant owner notifications, and recipient-scoped **AES-GCM Private Wax-Sealed Mail**.

### 06 · 22-Entry Smart Manual, Vector PDF AI Brief & Feedback
- Search 22 actionable guides in natural language inside **User Manual (`使用手册 · 智能查`)** with direct jump buttons.
- Export daily **AI Frontier Briefs** to crisp Chinese vector PDFs (`0` AI credits), or share ideas directly via the in-app **Feedback (`意见反馈`)** tab.

---

## 3. BYOK, Multi-Device Sync & Updating

- **Bring Your Own Key (BYOK)**: Connect your own OpenAI-compatible or Gemini API key locally with zero cloud credit consumption.
- **2-Device Sync**: Copy your personal sync code under **Membership → My Orders** to sync perks across up to 2 of your own devices (use Room Pairing Codes to invite friends, never share personal sync codes).
- **Silent In-Place Updates**: Toggle **Auto Update** or **Manual Update** under **System & Permissions**; local memories, bond progress, and entitlements are preserved across updates.

---

## 4. FAQ

**Q: Does PawMuse log passwords or typed messages?**
A: Never. Only keystroke timing and aggregate counters are used; `0 bytes` of typed text are read, stored, or uploaded. See [Privacy Statement](PRIVACY.md).

**Q: Can Intel Mac or Linux users run PawMuse?**
A: Native desktop packages currently target Apple Silicon macOS and Windows x64; Intel Mac, Linux, and tablet users can run the full zero-install **[Web App](https://pawmuse.feixucoffee.xyz)** with shared account perks.

**Q: How can I request a new pet or report a bug?**
A: Submit directly in the app's **Feedback** tab or open a **[GitHub Issue](https://github.com/ConnorAILaurent/PawMuse/issues/new/choose)**.
