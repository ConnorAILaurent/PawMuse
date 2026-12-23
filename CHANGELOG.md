# 更新日志 / Changelog

All notable public releases of **PawMuse (爪语)** are documented here.

---

## [v2.0.3] — 2026-12-23

### 🇨🇳 中文更新说明

- **📌 真正独立的桌面常驻体验（最小化/关闭绝不消失 + 跨桌面置顶）**：点击工作台窗口**最小化 (`-`)** 或 **关闭 (`×`)** 不再把宠物藏进程序坞/任务栏或退出，而是自动收敛为屏幕右下角透明无边框常驻挂件，且支持 **跨所有 macOS 桌面空间 / Windows 虚拟桌面置顶**，在微信、Word、浏览器任意切屏打字始终跟随陪伴；顶栏新增直观的 **「📌 挂到桌面」** 按钮。
- **🧭 原生顶部菜单栏（macOS「爪语」紧邻输入法区）与 Windows 系统托盘快捷切换**：无需展开大窗口，点击屏幕顶部菜单栏「爪语」或 Windows 系统托盘图标即可一键切换：四手联弹钢琴 / 赛博木鱼 / 安静陪伴、换班伴宠、暂停/恢复全局跟随、打开工作台或退出应用（完美保留你常用的拼音输入法，继续坚持打字正文 `0` 字节采集）。
- **✨ 内置智能自适应排版修复引擎**：引入 CSS Container Queries（`@container studio-stage`）与运行时 `ResizeObserver` 自愈守护双层引擎，任意缩放窗口（`960×660`–`2560`）时自动重排商城卡片、折行大按钮并智能收拢右栏，实现全尺寸零横向溢出、零文字裁切。
- **🎯 交互精修与大白话全面升级**：将「会员·盲盒·小卖部」置顶至左侧栏第 1 位；左下角新增 Codex 风格极简更新胶囊（平时静默显示版本，有新版时一点即下并覆盖保留全部记忆与权益）；将「桌面端与关于」合并进通用设置页；删除顶栏多余装饰圆点；将热力体检与记忆图谱全面改写为一眼看懂的大白话（《分数怎么算出来的？》《此刻状态小体检》《桌宠记住了你哪些习惯？》）。

### 🇺🇸 English Release Highlights

- **True Persistent Desktop Companion (Survives Minimize/Close + All Spaces)**: Minimizing (`-`) or closing (`×`) the Studio window now seamlessly folds into the transparent, frameless, always-on-top desktop pet across all macOS Spaces and Windows virtual desktops, plus a clear top-bar **Pin to Desktop** button.
- **Native macOS Top Menu Bar (`爪语`) & Windows System Tray Quick Switcher**: Lives right beside the macOS top-right input source indicator (preserving your favorite IME and 0-byte text privacy) for one-click mode switching (Piano Duet / Cyber Woodfish / Quiet), pet cycling, pause/resume, Studio restore, or clean exit.
- **Built-In Adaptive Layout Self-Healing Engine**: Combines CSS Container Queries (`@container studio-stage`) with a runtime `ResizeObserver` overflow guard to guarantee zero clipped payment buttons or horizontal overflow across every window size (`960×660` to ultrawide).
- **UX Polish & Minimalist Updater**: Pinned Shop to #1 in the left sidebar, added a Codex-style minimalist bottom-left update pill, consolidated desktop info into General Settings, removed redundant decorative traffic lights, and rewrote analytics & memory graph cards into clear everyday language.

---

## [v2.0.2] — 2026-12-22

### 🇨🇳 中文更新说明

- **🎬 极简专注伴奏舱（Concert Stage Mode · `Alt+Shift+P` / `Esc`）**：新增零弹窗干扰的全屏沉浸伴奏舞台，支持暖曜石黑 / 暖象牙白双画布一键切换、顶部隐私承诺胶囊、Yamaha C5 四手联弹 / 赛博木鱼 / 安静陪伴即时切歌，3D 活体伴宠无缝居中驻场。
- **🔒 实宠克隆默认纯端侧（`0 字节` 照片上传）**：实宠照片转 3D 默认采用浏览器/桌面端本地 Canvas 特征提取（原始照片完全不离开本机）；仅当用户显式开启「云端 AI 精识」时，才会发送 `<=384px` 缩略图作无状态识别且不落盘。
- **🎁 1vN 邀友换月卡升级 & 840×500 裂变海报卡**：支持一键导出带个人专属邀请码（`MUSE-XXXX`）的高清 PNG 邀友卡，每日战报卡亦支持自动嵌入邀请码与累计陪伴天数；后端采用 D1 单事务原子化绑定与月卡券核销。
- **📈 跨日亲密度里程碑与桌面内核加固**：主宠卡新增可视化下一级装扮解锁进度条；修复灭 Bug 街机计分条遮挡与点击拦截、赛博木鱼提示气泡被覆盖问题，并全面优化 macOS/Windows 全局键鼠权限检测、多屏悬浮窗定位与拖拽体验。
- **🔄 三端版本完全统一 & macOS 深层封签修复（2026-12-23 补丁）**：Web、macOS Apple Silicon (`.dmg`) 与 Windows x64 (`.exe`) 全部同步至 `v2.0.2`；修复 macOS `.app` 未做整包深层封签（缺少 `_CodeSignature/CodeResources` 与 `Info.plist` 绑定）导致 M 芯片 Mac 误判「已损坏」的问题，镜像内新增《首次打开必看.txt》且官网新增一键放行安装指引弹窗。

### 🇺🇸 English Release Highlights

- **Concert Stage Mode (`Alt+Shift+P` / `Esc`)**: Distraction-free immersive focus stage with Obsidian Dark & Warm Ivory themes, live privacy badge, instant switching between Yamaha C5 Four-Hand Duet / Cyber Woodfish / Quiet Companion, and seamless live 3D pet centering.
- **Local-First Pet Photo Cloning by Default (`0 Bytes` Uploaded)**: Photo-to-3D extraction now runs strictly on-device via Canvas by default. Optional cloud AI refinement (`<=384px` downscaled thumbnail, stateless, never stored on disk) runs only when explicitly opted in.
- **1vN Referral Posters & Atomic Rewards**: Export shareable `840×500` PNG invite cards and upgraded daily war-report cards carrying your referral code and companion day streak, backed by atomic D1 single-transaction claims & 30-day Pro voucher redemption.
- **Cross-Day Bond Milestones & Desktop Core Hardening**: Visual next-accessory milestone strip on the hero card; resolved Bug-Zapping scoreboard overlay/click issues and Cyber Woodfish speech persistence; hardened macOS/Windows input permission detection, multi-monitor positioning, and unified `v2.0.2` builds across all 3 platforms.

---

## [v2.0.1] — 2026-12-20

### 🇨🇳 中文更新说明

- **🔄 应用内版本检查与平滑升级**：新增「设置 → 桌面端与版本 → 检查更新」，一键比对最新版本与更新日志，自动匹配当前操作系统下载；覆盖安装自动保留本地宠物记忆、亲密度与已购权益。
- **🏠 双人 / 4 席「合租大房子」跨端云同步**：支持 1 人轻解锁 4 席团队房契（`¥4.90` 人均 `¥1.23`），生成配对码即可在 Web / macOS / Windows 之间秒连同居，解锁贴贴打盹、互喂鱼干、追毛线球、全寝四重奏、2×2 共享打卡契约与小窝日记。
- **💌 兜里掏红心火漆信 & 邮差汪定时递信**：支持托宠物从兜里掏出悄悄话发给搭子，以及每日早间 AI 前沿晨报（含 15 分钟微行动拆解与 0 爪力真实中文 PDF 导出）与晚间 23:00 暖心工作总结卡。
- **🐾 29 款 3D/2D 活体桌宠 & 实宠照 0.1s 变 3D**：默认 3D 软陶盲盒质感，支持键鼠实时追眼、Yamaha C5 采样四手联弹、实体宠物照片纯端侧提取生成 3D 分身，以及 31 件橱窗 DIY 穿搭。
- **🎮 全套午休解压玩法**：三阶段背后掏签筒展开决策灵签、摸头 5 连击打滚、6 味零食盘、赛博木鱼（`+1 功德`）、7 款物理逗宠玩具、20 秒灭 Bug 街机、`0.15s` 老板键秒藏与摸鱼画板。
- **🎁 好友裂变与轻解锁体系**：20 款经典宠物与核心能力永久免费起步；支持邀请 5 位新好友免费兑换 1 个月 Pro 会员（可循环），以及 `¥0.10` 起自愿小额打赏。

---

### 🇺🇸 English Release Highlights

- **In-App Version Check & Seamless Updates**: Added *Settings → Desktop & Version → Check for Updates* with OS-aware installer links. Re-installing over an existing copy preserves local pet memories, bond levels, and unlocked perks.
- **4-Seat Shared Cloud Dorm & Pocket Wax-Sealed Letters**: Pair up to 4 friends across Web, macOS, and Windows via a room code (`PAW-XXXX`) for live multi-pet interactions, a 2×2 focus check-in board, shared diary entries, and pocket-delivered secret letters.
- **AI Morning Brief (Vector Chinese PDF) & 23:00 Evening Recap**: Courier Shiba delivers daily AI frontier summaries with 15-minute micro-action plans and 0-credit PDF export, plus local-first evening work summaries & daily horoscopes.
- **29 Live 3D/2D Pets & 0.1s Local Photo-to-3D Clone**: Real-time eye tracking, Salamander Yamaha C5 four-hand piano duet, on-device photo color/ear extraction (your photo never leaves your device), and a 31-piece DIY wardrobe.
- **Complete Desk Stress-Relief Suite**: Physical fortune-tube ritual, 5-combo petting, 6-flavor snack tray, Cyber Woodfish, 7 physics toys (including laser chasing), 20-second Bug-Zapping arcade, 0.15s Boss-Key stealth disguise, and mini sketchpad.
- **Platform Support**: Native macOS (Apple Silicon `arm64 .dmg`), Windows (`x64 NSIS .exe`), and zero-install Web app (`https://pawmuse.feixucoffee.xyz`).
