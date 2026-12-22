# 隐私与本地优先承诺 / Privacy & Local-First Commitment

**[中文](#-中文说明) · [English](#-english-statement)**

---

## 🇨🇳 中文说明

**PawMuse（爪语）从架构底层坚持「本地优先、零文本监控」原则：**

1. **绝不记录或上传你打出的任何正文内容**
   - 键鼠同步动画、四手联弹钢琴音符、赛博木鱼与每日敲击统计**仅感知按键节拍与计数**，不读取、不存储、不上传你输入的聊天、密码、代码或文档正文（正文 `0 字节` 上云）。
2. **实体宠物照片默认纯端侧处理（0 字节上传）**
   - 「上传照片变 3D」**默认采用纯本地 Canvas 算法**在你的浏览器 / 桌面端直接提取毛色、耳型与轮廓特征生成 3D 分身，**默认 0 字节照片上传至服务器**。
   - 仅当你**主动切换**「☁️ 云端 AI 精识」开关时，才会在本机先将图片压缩为 `<=384px` 缩略图进行无状态特征识别（识别完成后即时释放，不落盘留存；若本地压缩失败则自动停留在纯本地模式）。
3. **不越权读取外部系统日历或通讯录**
   - 桌面提醒仅基于你在 PawMuse 内主动设置的 4 套本地节律（定时递信与生日、喝水护眼打卡、番茄钟与「一起写完」契约、爪爪便利贴），绝不索取系统通讯录、短信或外部日历权限。
4. **AI 能力透明可控（支持 BYOK 自带 API Key）**
   - 只有在你**主动点击**「AI 改写 / 15 分钟微行动拆解 / AI 对话」时，才会向所选模型发送你明确提交的那段指令；你也可以随时填入自己的 API Key 直连使用，免消耗云端爪力。
5. **跨端合租与云同步最小化存储**
   - 仅当你主动开启「双人/4 席合租大房子」或跨端账号同步时，才同步配对码、宠物外观状态、互动事件、你主动寄出的悄悄话与权益状态，以便在 Web / Mac / Windows 间互通。

---

## 🇺🇸 English Statement

**PawMuse is built from the ground up with a Local-First, Zero-Keystroke-Text-Logging principle:**

1. **Zero Keystroke Text Logging or Upload**
   - Keyboard/mouse animations, Yamaha C5 piano duets, Cyber Woodfish, and daily typing stats respond only to key rhythm and aggregate counts. We **never read, store, or upload** the actual text you type (messages, passwords, code, or documents — `0 bytes` uploaded).
2. **On-Device Pet Photo-to-3D Extraction by Default (`0 Bytes` Uploaded)**
   - Photo-to-3D cloning **defaults to pure on-device Canvas extraction** — fur palette and ear/silhouette features are computed locally and **0 bytes leave your machine**.
   - Only if you **explicitly toggle on** optional Cloud AI Refinement is a downscaled `<=384px` thumbnail sent statelessly for trait recognition (never stored on disk; any compression failure falls back to local-only).
3. **No Unauthorized Calendar or Contacts Access**
   - Reminders rely strictly on the 4 built-in desktop rhythm tools you explicitly configure inside PawMuse (scheduled letters & birthdays, hydration/eye-care nudges, focus pact & Pomodoro, sticky notes).
4. **Transparent AI & BYOK Support**
   - AI requests occur only when you explicitly trigger an AI action (rewrite, 15-minute brief breakdown, chat). Bring Your Own Key (BYOK) is supported with zero artificial restrictions.
5. **Minimal Cloud Sync Only When Opted In**
   - Cloud sync (via Cloudflare Workers & D1) is used only when you explicitly join a 2-seat/4-seat Shared Dorm or sync your account across Web, macOS, and Windows.
