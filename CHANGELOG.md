# 更新日志 / Changelog

All notable public releases of **PawMuse (爪语)** are documented here.

---

## [v2.2.4] — 2026-12-26

### 🇨🇳 中文更新说明

- **💌 「AI 晨报 / 每日总结信 / 今日星运」全面接入三信使跑动递信仪式**：
  - 在桌面悬浮操控坞点击 `🌅 AI晨报`、`✉️ 总结信` 或 `🔮 星运` 不再突兀直接弹窗，而是 **0ms 触发 3D 信使阿柴奔跑衔信递到桌前**（后台静默拉取最新实时资讯并自动注入），点击火漆信封再拆封阅读。
- **🔮 档案与星运双向同步（填一次永不重复询问）**：
  - 在「档案与亲密度」补齐出生日期、称呼、星座与生肖的原生内联联动；填写生日自动推算星座与生肖，此后点开 `🔮 星运` 直接触发信使递送今日运势信，无需再次填写配置页。
- **🪟 桌面悬浮阅读浮窗彻底去除四周黑晕**：
  - 透明悬浮模式下打开 `今日轻记`、`AI 晨报`、`总结信`、`星运` 与 `小屋私信` 时，外层背景改为完全透明且关闭全屏高斯模糊，窗口尺寸紧贴内容卡片并自动暂隐底部桌宠，阅读清爽无遮挡。
- **🤫 15 分钟真静音持久化 & 🎹 钢琴循环永久免打扰**：
  - 点击「静音 15 分钟」持久化写入免打扰截止时间戳，全面静默主动搭话、打字吃零食气泡、连删安抚、看剧弹幕与钢琴提示，并在操控坞顶栏显示 `🤫 Xm` 倒计时徽标；钢琴曲播完点击 **「继续循环 · 不再提醒」** 后永久静默该曲循环弹窗。
- **🎙️ 4 套系统原生神经语音播报引擎（告别机械合成音）**：
  - macOS 新增 `AVFoundation` 原生桥接直调系统高自然度神经人声，Windows 自动优选 Edge/Microsoft Natural 神经声库，提供 4 套精调预设随时切换与试听：
    - `🎀 豆包感 · 温柔女声`（macOS Siri Linfei / Windows Xiaoxiao Natural）
    - `🎙️ Gemini Live 感 · 磁性男声`（macOS Gryphon Li-Mu / Windows Yunxi Natural）
    - `🌸 清甜治愈 · 软糯女声`（Shufen / Xiaoyi）
    - `☕ 深夜电台 · 温润男声`（Chenghan / Yunjian）
- **🛡️ 45% 小缩放气泡防顶边裁切 & Windows `<25 MiB` CI 实机安装闭环**：
  - 新增 `bubble-card` 动态扩窗分级与 `top: 8px` 安全钳位，彻底根治小缩放下主动气泡被顶边截断问题；Windows NSIS 安装包内嵌 WebView2 引导稳定控制在 `22.0 MB` 并通过 GitHub Actions 实机安装、启动与卸载全链路烟雾测试。

### 🇺🇸 English Release Highlights

- **3-Letter Courier Delivery Ceremony**: Clicking **AI Morning Brief**, **Daily Summary**, or **Daily Horoscope** in the floating dock now triggers an instant 0ms Courier Shiba animation carrying a wax-sealed envelope (live data fetched in the background) before unfolding to read.
- **Bi-Directional Profile ↔ Horoscope Sync**: Setting birthday/zodiac once in Pet Profile automatically persists and skips repeat horoscope setup dialogs.
- **Zero-Halo Transparent Floating Modals**: Floating reading cards (Lingjian Planner, Morning Brief, Summary, Horoscope, Private Mail) now render with fully transparent backdrops and zero dark blur halo around the card edges.
- **Persistent 15-Minute Mute & Permanent Silent Piano Loop**: Muting for 15 minutes persists across auto bubbles with a live `🤫 Xm` badge; clicking **Keep Looping · Don't Ask Again** permanently silences end-of-track prompts.
- **4 Studio-Tuned Native Neural Voices**: Added native macOS `AVFoundation` neural TTS bridging and Windows Natural voice selection featuring **Doubao-style Warm Female**, **Gemini-Live-style Resonant Male**, **Sweet Cozy Female**, and **Late-Night Radio Male**.
- **Top-Safe Bubble Clamping & CI-Verified Windows Installer**: Fixed top-edge clipping on 45% compact scale and verified the `22.0 MB` Windows x64 installer through automated install/launch/uninstall CI checks.

---

## [v2.2.3] — 2026-12-26

### 🇨🇳 中文更新说明

- **🎛️ 桌面悬浮操控栏重构为 318px 苹果磨砂统一控制卡**：
  - 将原本分散拉宽的三条胶囊栏整合为紧凑对称的 `318px` 磨砂玻璃控制卡，操作区集中、间距克制、手势顺手。
- **🧩 6 大悬浮气泡弹窗顶边稳态定位与防遮挡**：
  - 重构 `逗 / 喂 / 切宠 / 琴 / 聊 / 玩法` 全部 6 个悬浮面板的动态扩窗与顶边安全锚定，确保展开面板时下方完整露出 3D 小柴犬，零截断零重叠。

### 🇺🇸 English Release Highlights

- **Unified 318px Apple-HIG Frosted Floating Control Deck**: Consolidated the three wide pill bars into one compact, balanced frosted glass control card.
- **Viewport-Safe Top-Anchored Popovers**: All 6 floating popovers (Toys, Snacks, Switch Pet, Piano, Chat, More Play) auto-expand cleanly with zero clipping while keeping the 3D pet unobstructed below.

---

## [v2.2.2] — 2026-12-26

### 🇨🇳 中文更新说明

- **📐 桌面透明悬浮窗待机面积缩减 84.7% & 三态收起模式**：
  - 重构透明悬浮窗按需动态扩缩机制，日常待机窗口从 `476×544` 收缩至紧贴宠物的约 `216×184`（不再存在上方数百像素透明误挡区域，彻底避免遮挡微信/浏览器点击）；
  - 新增操控坞 **自动收起 / 手动收起 / 始终展开** 三态切换，并修复物理抽签卷轴顶部裁切问题。

### 🇺🇸 English Release Highlights

- **84.7% Smaller Idle Transparent Floating Footprint**: Dynamic on-demand window sizing shrinks the idle desktop pet window to `~216×184` so invisible hitboxes never block clicks on underlying apps, paired with **Auto / Manual / Always-Open** dock modes and full viewport-safe fortune scrolls.

---

## [v2.2.1] — 2026-12-26

### 🇨🇳 中文更新说明

- **🧊 2–4 人「同居小屋」全员升级真 Three.js 3D 活体宠物与完整 3D 互动动画**：
  - 彻底将同居小屋（双人小窝 & 4 席宿舍大房子 + 入住引导预览）升级为与主桌宠同源的 **实时 Three.js 3D WebGL 活体舞台**（告别静态图），支持每只 3D 宠物实时眨眼、呼吸、摇尾、朝向室友张望及自主动作循环。
  - 全部跨宠互动按钮（**🖐️ 摸摸头 / 🐟 喂鱼干 / 🧶 逗它玩 / 😜 闹一闹**）与 4 格全体互动（**贴贴打盹 / 互喂鱼干 / 追毛线球 / 全寝四重奏**）全面接入真实 3D 动画：**3D 软陶抚摸大手**轻揉头顶、**3D 小熊厨师现场烤鱼/冲冰美式并亲口喂食**、**3D 旋转珊瑚毛线球**在胸前爪下扑抓互动、以及 **3D 热舞/贴贴/四重奏合奏**，同时向对方主人推送实时互动通知。
- **📜 修复「使用手册」与「意见反馈」滚动锁死问题**：
  - 为最左侧「📚 使用手册 · 智能查」与「💬 意见反馈」补齐弹性纵向滚动容器约束，全站 12 个导航页全部通过真实滚轮滑动验收，长指南与反馈历史均可顺滑浏览。

### 🇺🇸 English Release Highlights

- **Full Live Three.js 3D Pets & 3D Interactions in the 2–4 Person Co-Living Room**:
  - Replaced static room thumbnails with real-time **Three.js WebGL 3D `Pet3DCanvas`** rigs across 2-seat, 4-seat, and onboarding previews — matching the main desktop pet's full 3D visual fidelity and animations.
  - Wired **Pet Head (`3D sculpted petting hand`), Feed (`3D bear chef grilling & serving dishes`), Play Toy (`3D spinning coral yarn ball` swatted by 3D paws), Tease (`3D playful dance`)**, plus group **Cuddle / Share Snack / Yarn Play / Quartet Ensemble** to real 3D animations with instant owner notifications.
- **Scroll Fix for User Manual & Feedback Panels**:
  - Fixed flex vertical scroll containers on **User Manual** and **Feedback** panels and verified smooth wheel scrolling across all 12 sidebar views.

---

## [v2.2.0] — 2026-12-26

### 🇨🇳 中文更新说明

- **📋 「灵笺轻记」深度融入桌宠第 3 栏「今日任务」与浓缩黑磨砂临期提醒卡**：
  - 全新 PawMuse 暖奶油×深炭黑×焦糖琥珀杂志级「今日轻记」弹窗：顶栏「心力四区预算（绿/黄/橙/红区）」×「此刻最先的一件」AI 聚焦卡，恢复性安排（健康/社交/休闲）不透支心力并受减负保护。
  - 深度复刻原版「灵笺」自然语言理解引擎：支持整段中文口语自动拆分为多条日程（自动剥离口水词并继承日期上下文）、对话式指令（「今天好累帮我减负」「把周报挪到明天下午」）、实时具体化改写联想、一键拆出 3 个低门槛可勾选微步骤，以及内嵌 2 分钟破冰倒计时与独立「提醒节奏」页（提前提醒窗口 / 轻声语音 / 夜间免打扰）。
  - 桌宠头顶临期提醒升级为 **浓缩黑磨砂灵动提醒卡**：高对比暖金脉冲倒计时 + 轻柔物种叫声 & 温和中文语音提醒 + 一键「完成 / 推迟10分 / 知道了」，老板键 `Alt+B` 与夜间免打扰自动静默。
- **📚 最左侧栏新增智能「使用手册 · 智能查」**：
  - 内置自然语言同义词意图检索引擎，支持直接搜口语问题（如「Mac 打不开怎么办」「四手联弹为什么只有一只手」「两台电脑同步会员」「怎么提醒开会」），置顶呈现精准直答卡与 **「带我去用 ↗」** 一键跳转按钮。
  - 全面覆盖全站 8 大模块 22 条精选操作指南，附「3 分钟新手 4 步上手」「全局快捷键速查」与一键转问 AI 伴侣兜底；全部 12 项左侧导航稳固适配 1440×900 / 1280×800 视口，零滚动零裁切。
- **🏡 2–4 人「同居小屋」全面做活（活体动作 × 今日状态名片 × 跨宠互动通知 × 私密火漆邮件）**：
  - 房间内所有 2–4 只宠物不再静止：每只宠物自主轮换敲字微弹跳、开心蹦跳、左右串门晃动、暖毯打盹（冒 `zZ`）与可爱悬浮小台词；被互动时触发专属弹跳与粒子特效。
  - 点击房间内任意宠物即可展开 **「宠物今日状态名片」**，实时查看其 **今日亲密度等级（V1–V10 + XP）与今日打字字数/键数**（云端心跳实时同步，支持最多 4 人真实联机）。
  - 支持直接对他人宠物 **「摸摸头 / 喂鱼干 / 逗它玩 / 闹一闹」**，互动完成后**对方主人即时收到互动通知与桌宠冒泡提醒**，并在右侧「互动消息」栏支持一键回摸。
  - 写信台升级 **「🔒 指定收件宠物私密邮件」**：2–4 人同居房间内采用端到端 AES-GCM 加密与收件会话隔离，私密火漆信仅发件人与指定收件主人可见。

### 🇺🇸 English Release Highlights

- **Deep Lingjian Light-Planner Integration & Espresso-Noir Pet Reminder Card**:
  - Added a 4th pill (**Today's Tasks**) on Row 3 of the pet dock opening a warm editorial planner sheet with a 4-zone Heart-Energy Budget (restorative activities cost 0 energy and are protected during replanning) and a smart-ranked #1 Focus Spotlight.
  - Multi-clause Chinese natural-language capture strips spoken fillers, splits rambling sentences into multiple structured tasks, recognizes conversational commands (e.g., overload gentle replan / move task to tomorrow), offers concrete rewrite suggestions, 1-click 3-step micro-task splitting, an inline 2-minute icebreaker timer, and a dedicated Reminder Rhythm panel (lead time, gentle voice, quiet DND hours).
  - Upgraded approaching-deadline alerts to a sleek frosted **Espresso-Noir floating notification card** with gentle species sound + soft TTS voice and 1-click Complete / Snooze 10m actions.
- **Smart Interactive User Manual in Left Sidebar**:
  - New **User Manual (`使用手册 · 智能查`)** covering 22 actionable guides across all 8 modules with conversational synonym-expanded search, instant direct-jump actions, 4-step quick start, and keyboard shortcut drawer — with all 12 sidebar items fitting cleanly without scroll clipping.
- **Living 2–4 Person Co-Living Room**:
  - Pets in the 2- and 4-seat room now animate autonomously (typing bounce, happy hop, swaying visit, cozy nap with `zZ`, floating mini quotes, and reactive jumps on interaction).
  - Click any pet to inspect its live **Daily Status Card** (live Bond Level V1–V10 + today's word/keystroke count synced over Cloudflare D1 for up to 4 real members).
  - Direct cross-pet interactions (pet, feed, play, tease) push real-time interaction notifications to the other pet's owner; **Private Sealed Mail** uses AES-GCM recipient-scoped envelopes so only sender and chosen recipient owner can read private letters in multi-member rooms.

---

## [v2.1.9] — 2026-12-26

### 🇨🇳 中文更新说明

- 修复 macOS/Windows 桌面端更新覆盖机制（macOS 静默挂载 DMG + 强制校验包内 `Info.plist` + 原子原地覆盖重启；Windows 拉起安装器后优雅退出释放文件锁）。
- 左侧栏新增「意见反馈」入口直达创始人后台反馈箱，支持实时查看采纳与上线进度。

---

## [v2.1.7] — 2026-12-25

### 🇨🇳 中文更新说明

- **📰 「PawMuse · AI 日报」全面升级（前沿资讯 × 每日一练）**：
  - 全新极简白纸编辑版式：顶部蓝紫竖杠「今日 AI 导语综述」主卡 + 行内彩色分类胶囊（`AI圈大事件` / `AI产品新解` / `行业风向标` / `开源新模型` / `前沿论文 · 预印本`）+ 高信息密度中文洞察与原文溯源直达。
  - 新增并打通 **量子位 AI、TechCrunch AI、Hugging Face、Hacker News AI 与 arXiv** 五路真实公开 AI 前沿信息源，内置严格 AI 主题过滤与诚实溯源标注，并同步升级 0 爪力中文矢量 PDF 导出。
  - 底部新增互动 **「每日一练（15 分钟）」** 实战卡片（如 Prompt / RAG / Agent 选型题），支持一键展开三步思考拆解并召唤桌宠陪跑 15 分钟专注计时。
- **⚙️ 左侧栏新增第 10 项「系统与权限」中心（自适应零裁切）**：
  - 精准填补底舱上方留白，10 项导航在 1440×900 与 1280×760 桌面视口下均自适应舒展、零滚动零裁切。
  - 内置 **macOS / Windows 双端官方权限与安装分步引导**（严格遵循系统设置 → 隐私与安全性官方路径）、桌面通知权限实时检测与测试按钮、3D/2D 渲染引擎与桌宠尺寸快捷偏好、隐私透明说明以及自动/手动版本更新管理。
- **💗 每日亲密度上限提升至 200/天 + 会员期阶梯提额**：
  - 基础免费每日互动亲密度上限由 30 全面提升至 **200 / 天**；不同会员有效期内自动享受阶梯提额：**Plus 月度会员 350 / 天（+150）**、**Pro 永久全图鉴 500 / 天（+300）**、**Ultra 终身会员 800 / 天（4× 极速）**，月卡到期自动平稳恢复基础额度，并在「档案与亲密度」与「会员订阅」页清晰呈现。

### 🇺🇸 English Release Highlights

- **PawMuse AI Daily Editorial Overhaul & 15-Min Daily Practice**:
  - Redesigned into a crisp white editorial newspaper layout with an indigo-accented Daily Executive Digest, inline colored category pills, clickable source links, and upgraded 0-credit searchable Chinese vector PDF export.
  - Aggregates 5 live public AI frontier feeds (QbitAI, TechCrunch AI, Hugging Face Blog, Hacker News AI, and arXiv) with strict AI-topic filtering and transparent live/cached/curated provenance labels.
  - Added an interactive **Daily Practice (15-Min)** scenario card with expandable 3-step thinking frameworks and one-click pet Pomodoro launch.
- **New 10th Sidebar Item: System & Permissions Center**:
  - Responsively calibrated 10-item sidebar with zero clipping or awkward whitespace across desktop heights.
  - Built-in Apple-Settings-style **macOS / Windows official setup & permissions guides**, live Notification permission checker/tester, quick 3D/2D & scale preferences, and integrated Auto/Manual updater.
- **Raised Daily Bond XP Cap (200/day) + Tiered Membership Boosts**:
  - Raised base daily interaction bond XP cap to **200/day**, with active membership boosts: **Plus 350/day (+150 during active term)**, **Pro 500/day (+300 permanent)**, and **Ultra 800/day (4× lifetime)**, automatically reverting cleanly to 200/day if a monthly term expires.

---

## [v2.1.6] — 2026-12-25

### 🇨🇳 中文更新说明

- **🎨 9 套「氛围场景主题整包」全舞台六合一强感知换肤 + 商场单行左对齐**：
  - 彻底修复杂货商场主题整包被旧样式强行竖排居中的排版问题，统一为与上方商品完全一致的水平左对齐卡片，并新增 3 色舞台预览色卡与一键切换/恢复默认控制。
  - 穿戴或 10 秒试穿任一主题整包（深夜影院、爵士雨夜咖啡馆、鎏金招财工位、樱花京都茶室、赛博霓虹极客舱、魔法古堡图书馆、济州海风假日桌、奶油治愈烘焙屋、锦鲤暴富好运局），即同步切换 **舞台沉浸光影背景 + 专属 3D 立体场景布景（爆米花桶/旋转黑胶/朱红鸟居/赛博双塔/水晶球/蛋糕架等）+ Three.js 三维色温光照 + 成套潮流穿搭 + 炫彩 RGB 键鼠 + 12 枚专属主题粒子雨**，一眼焕然一新。
- **💗「档案与亲密度」页亲密度成长工作坊视觉重塑与位置下移**：
  - 将亲密度成长模块移至桌宠护照、主人档案与长期记忆库之后，首屏优先呈现核心宠物档案；顶栏「V1 初遇萌芽 ↓」胶囊支持一键平滑直达下方成长阶梯。
  - 摒弃高密方格框墙，改用 **深金圆形等级徽章 + 平滑香槟金进度条 + V1–V10 横向 10 节点进度轨 + 通透细线 2×5 双列里程碑清单 + 无边框 3×2 获取方式指南**，简洁耐看。
- **🧭 左侧栏垂直间距精密校准（9 项完整固定、零裁切）**：
  - 精细校准常规桌面窗（`1240×800`）与矮屏笔记本（`≤780px` / `≤700px` 高度）下的侧栏行高与分组留白，全部 9 项入口稳稳固定在底部宠物状态舱上方，空间恰到好处、彻底告别裁切与隐藏。

### 🇺🇸 English Release Highlights

- **9 Full-Stage 3D Theme Packs & Left-Aligned Bazaar Rows**:
  - Fixed legacy column centering on Theme Pack rows in the Bazaar — every row now renders as a crisp, single-row left-aligned card with 3-color stage swatches and instant toggle/reset.
  - Equipping or 10-second previewing any of the 9 Theme Packs now transforms **6 layers at once**: full-stage backdrop gradient & glow, bespoke animated **3D scenic backdrop props** (cinema marquee & popcorn tub, spinning vinyl deck, Kyoto torii & sakura bonsai, cyber neon monoliths & holo ring, magic crystal orb, beach parasol, bakery cake stand, lucky fortune wheel), dynamic Three.js rim lighting, coordinated full wardrobe outfit, RGB keyboard/mouse glow, and 12 custom themed particles.
- **Redesigned Apple-Craft Bond Progression Atelier (Moved Below Profiles)**:
  - Relocated the V1–V10 Bond Progression section cleanly beneath the Pet Passport, Owner Profile, and Memory Vault, with a clickable top-bar jump pill (`V1 ↓`).
  - Rebuilt with a sculptural crest medallion, champagne-gold progress bar, 10-node horizontal horizon rail, airy 2-column hairline milestone list, and borderless 3×2 earning guide tiles.
- **Precision Left Sidebar Spacing (All 9 Items Fixed Above Pet Card)**:
  - Tuned vertical cadence across standard (`800px`) and compact laptop (`≤780px` / `≤700px`) heights so all 9 navigation items sit cleanly fixed right above the bottom pet status dock with zero clipping or overflow.

---

## [v2.1.5] — 2026-12-24

### 🇨🇳 中文更新说明

- **🧭 主流旗舰级极简侧栏重构（11 项 → 9 项，一屏铺满零重复）**：
  - 借鉴微信、小红书、抖音、支付宝与 Apple HIG 桌面端信息架构原则，收束重复与分散入口：将「真宠 3D 克隆」直接提拔为「萌宠图鉴」页内第二分段标签，合并「状态体检 + 专注与记忆」为统一的 **「状态与专注」**（`📊 今日状态` \| `🎯 专注与记忆`），并将「萌宠同居小屋」精简为 **「同居小屋」**。
  - **9 大侧栏入口与页内大标题 100% 严格同名**：`会员与商场`、`邀请好友`、`萌宠图鉴`、`衣帽橱窗`、`档案与亲密度`、`钢琴联弹`、`同居小屋`、`AI 助手与晨报`、`状态与专注`。
- **✍️ 全站消费级文案统一与品牌词保留**：
  - 全面清理全站界面与提示语中的开发黑话、生硬缩写与旧数量词，全站统一同步最新 **36 款萌宠、74 件衣帽穿搭与 33 首完整钢琴曲**，并把技术缩写改写为更自然的大白话（如 `自带 API Key`、`快捷短语与中英提示`、`帮写与晨报`、`查看一周示例`）。
  - 完整保留 **「🎬 伴奏舱」「✉️ 爪爪递信」「AI 爪力」「记忆护照」「邮差汪」** 等核心特色品牌词。

### 🇺🇸 English Release Highlights

- **Streamlined 9-Item Mainstream Desktop Sidebar (Down from 11, Zero Duplicates)**:
  - Inspired by leading super-apps and Apple HIG desktop navigation patterns: promoted *Real Pet 3D Clone* to the 2nd segmented tab inside *Pet Gallery*, unified *Status Checkup* + *Focus & Memory* into one clean **Status & Focus** hub (`Today's Status` \| `Focus & Memory`), and simplified *Shared House* naming.
  - **100% Sidebar-to-Header Title Parity**: Every single one of the 9 sidebar entries now matches its exact in-page heading verbatim.
- **App-Wide Consumer Copy Polish & Brand Identity**:
  - Replaced technical jargon, internal placeholders, and outdated counts across all screens with clear, human-friendly wording reflecting all **36 live pets, 74 wardrobe items, and 33 full piano songs**, while preserving signature PawMuse brand terms (*Concert Stage*, *Paw Letter*, *Memory Passport*, *Courier Shiba*).

---

## [v2.1.4] — 2026-12-24

### 🇨🇳 中文更新说明

- **⚡ 用户自由选择「自动更新 / 手动更新」双模式引擎**：
  - 在 **「设置 → 桌面端与版本」** 与 **「版本查看与检查更新」** 卡片中新增清晰的分段偏好开关，默认开启 **「⚡ 自动更新」**，也可一键切为 **「🖐️ 手动更新」**（仅提示新版，完全由你决定何时下载）。
  - **联网自动检测 + 64 位 SHA-256 强制校验**：在自动更新模式下，应用启动、断网重连及每 30 分钟联网检测到新版时，桌面端原生 Rust 更新引擎会自动从官方白名单源下载安装包，**严格比对 64 位 SHA-256 校验码**（校验不通过立即自动删除文件绝不运行），验证无误后自动拉起安装器；Web 端则温和倒计时刷新加载最新版本。
- **📢 云端全员旧版本更新提醒通道**：
  - 历史旧版本用户在打开应用或联网恢复时，将自动收到新版更新提示卡片与系统桌面通知（严格遵守 0 隐私采集底线，无需填写手机号或邮箱），点击一键即可直达新版安装包。
  - 覆盖安装全程自动保留本地宠物记忆护照、亲密度阶梯与全部已购权益。
- **🍳 完整保留 v2.1.3 全部互动剧场**：全 12 味厨师宠现场制作/端盘/亲口喝光吃光剧场（含现萃冰美式与深夜暖胃拉面）、底部双排对称操作坞与贴头顶冒泡气泡持续稳定优化。

### 🇺🇸 English Release Highlights

- **User-Selectable Auto Update / Manual Update Engine**:
  - Added a clean segmented preference toggle (`⚡ Auto Update` / `🖐️ Manual Update`) inside both *Settings → Desktop & Version* and *Version & Updates*.
  - **Network-Aware Auto-Updater with Mandatory SHA-256 Verification**: In Auto Update mode, whenever online (on launch, reconnect, or 30-minute checks), the native Tauri/Rust updater automatically downloads the official installer from an allowlisted origin, verifies the exact 64-hex SHA-256 digest before launching (deleting the file immediately on any mismatch), and gently reloads the Web edition when a newer build ships.
- **Cloud Update Notice Delivery for Previous Versions**:
  - Users running older installations automatically receive a clean floating update notice card and optional OS notification upon launch or reconnection — with zero email/phone collection — and upgrading in place preserves all memories, bond progress, and unlocked perks.
- **Full v2.1.3 Culinary Theater Preserved**: Includes all 12 live 3D/2D Chef Pet dishes (Iced Americano, Late-Night Ramen, etc.), unified 2-row bottom dock, and head-hugging comic speech bubbles.

---

## [v2.1.3] — 2026-12-24

### 🇨🇳 中文更新说明

- **👨‍🍳 全食物「3D/2D 厨师宠现场制作 → 托盘端送 → 宠物亲口吃喝」完整互动剧场**：
  - 点单投喂任一美食时，一只戴高筒褶皱白厨师帽、系红领巾与咖啡围裙的盲盒小厨师宠会在暖木料理台旁现身，用双厨师手现场完成两步专属工艺，再用胡桃木托盘「叮！」地端到主宠桌边。
  - **☕ 新增「现萃冰美式」与「🍜 深夜暖胃拉面」，凑齐 12 味 3×4 对称美食盘**：
    - **现萃冰美式 & 元气奶茶**：厨师宠先投入透亮冰块 / 黑糖珍珠，再举起铜色手冲壶倾斜倾倒浓缩或牛乳茶（透明杯内液面实时涨满并浮起金黄油脂），端给宠物后，宠物会 **双爪捧杯仰头咕嘟咕嘟分三口把液面真实喝光光**！
    - **全部 10 款固体美食（烤小鱼干 / 秘制肉条 / 黄金鸡腿 / 草莓蛋糕 / 焦糖爆米花 / 三文鱼寿司 / 草莓甜甜圈 / 抹茶舒芙蕾 / 深夜拉面 / 冻干粒）**：逐一配备专属制作工艺（铁板烤盘锅铲翻炒、奶油裱花袋、爆米花铜锅、竹卷寿司垫、拉面热汤勺、密封零食罐等），端上后宠物双爪捧起大口咔嚓享用并逐口缩小飞溅碎屑。
  - **2D / 3D 双引擎同步 + 厨房专属 WebAudio 音效**：内置清脆加冰、现萃倾倒、铁板滋滋、裱花撒粉、上菜餐铃与咕嘟饮用音效；点击桌面咖啡摆件或打赏冰美式成交后也会立刻触发厨师现萃端杯演出。
- **🧩 投喂美食盘高度与分阶段旁白优化**：美食盘自动上移避开底部双排操作坞并增加视口安全滚动，全程配合头顶冒泡旁白实时播报制作与吃喝进展。

### 🇺🇸 English Release Highlights

- **Live Chef Pet Cooking → Serving → Self-Drinking/Eating Theater (3D & 2D Synced)**:
  - Ordering **any** food or drink summons a blind-box Chef Pet (tall pleated white toque hat, red neckerchief, espresso apron & animated chef paws) at a miniature wooden bistro counter to craft the dish in 2 signature steps, carry it over on a walnut serving tray (`ding!`), and hand it to your pet.
  - **New Signature Menu Items — Fresh Iced Americano & Late-Night Ramen (12 Symmetrical 3×4 Dishes)**:
    - **Drinks (Iced Americano & Boba Milk Tea)**: Watch 3D/2D ice cubes or pearls drop in, a copper gooseneck pitcher pour a flowing espresso/milk stream as the liquid level rises inside the clear cup, and your pet hold the cup in both paws to **visibly drink the level down gulp by gulp**!
    - **All 10 Solid Dishes**: Each features bespoke crafting animations (sizzling skillet & spatula flips, cream piping, popping kettle, sushi mat, ramen ladle, treat jar scoop), tray delivery, and bite-by-bite eating with flying crumbs.
  - **Dedicated Culinary Audio & Polish**: Added WebAudio ice clink, pour, sizzle, sprinkle, serving bell ding, and sipping cues; raised the 12-dish popover above the 2-row bottom dock with safe viewport scrolling and synced live bubbling speech narration.

---

## [v2.1.2] — 2026-12-24

### 🇨🇳 中文更新说明

- **☕ 温情防打扰冰美式机制重构**：彻底取消高频 80 键弹窗，改为仅在 **连续高强度码字满 2 小时**（停顿超 10 分钟自动重置计时）或 **单日累计敲键达 20,000 键** 时才温柔建议休息并请它来杯冰美式，且 **每日严格最多触发 1 次**；同步修复提醒横条排版，让 `×` 关闭按钮紧贴同行右侧绝不掉行。
- **🎛️ 底部合并双排对称操作坞**：移除原本割裂在宠物头顶的悬浮工具条，将场景切换（`工作 / 陪看 / 联弹 / 小憩`）、缩放（`- 100% +`）与 `⋯玩法` 下移至键盘正下方，与主互动栏合并为居中对称的 **底部双排操作坞**，去重冗余拖拽柄与按钮，`⋯玩法` 抽屉自动向上展开且与亲密度条互斥防遮挡。
- **💬 贴头顶冒泡式对话气泡**：修复宠物缩小（如 `40%–45%`）时主动交流气泡飘远压住番茄钟的问题；改为随缩放比动态锚定在宠物头顶正上方，并配备 **双层递进冒泡小圆点（● ·）** 指向宠物额头，交流更亲近自然。

### 🇺🇸 English Release Highlights

- **Respectful Heavy-Work Coffee Tip Guard**: Replaced the low-threshold prompt with a genuine work-session guard — triggers **only** after **2+ hours of continuous typing** (resets after a 10-minute break) or **20,000+ daily keystrokes**, strictly capped at **once per day**, with a clean single-row banner where `×` stays aligned on the right.
- **Unified Symmetrical 2-Row Bottom Control Dock**: Eliminated the split floating toolbar over the pet's ears and merged Scene Modes (`Work / Watch / Duet / Chill`), Scale (`- % +`), and `More Play` directly beneath the main dock into a centered 2-row bottom hub, with an upward-opening drawer that auto-clears the bond HUD.
- **Head-Hugging Comic Bubbling Speech**: Fixed scaled-down (`40%–45%`) speech bubbles drifting upward over the Pomodoro card; bubbles now dynamically hug right above the pet's ears at every scale with cascading comic thought-bubble dots (`● ·`) pointing straight down to your companion.

---

## [v2.1.1] — 2026-12-24

### 🇨🇳 中文更新说明

- **📐 网页官网 + 桌面客户端全尺寸窗口自适应架构重构**：
  - **网页官网（`1440 → 1024 → 780 → 430px`）**：彻底修复 `1024px` 顶栏导航折行变胖与 `430px` 按钮竖排冲出顶栏问题；引入 `text-wrap: balance` 消灭 Hero 标题/副标题单字孤行；`<=980px` 自动隐藏独立占行的装饰徽章；`<=540px` 预览卡头部安全折行，彻底消除右侧裁切。
  - **桌面端与网页工作台（`1280 → 1080 → 900 → 740 → 560px`）**：桌面客户端最小可缩放尺寸下放至 **`720×580`**（完美支持笔记本半屏分屏）；顶栏采用三级优先级平滑收起，彻底消除窄窗截断与左端 `2px` 残影；左侧栏在 `640px` 短屏下独立滚动绝不腰斩「萌宠同居小屋」，并在 `<=680px` 自动切换为 **58px 原生极简图标轨**（所有图标严整中轴居中，释放超大主操作区）。
  - **窄窗智能伴宠避让**：当窗口缩至 `<=1080px` 隐藏右栏时，3D 桌宠自动收纳为右下角精致高对比小胶囊（`● 展开 3D 舞台`，随时一点展开/收起），彻底不再遮挡价格、会员卡、图鉴与 `+ 购物车` 按钮；底栏控制条锁定单行不折碎。
  - **全站排版细节精修**：全局启用 `lining-nums tabular-nums` 彻底消除老式不齐线跳动数字（`¥4.90` / `¥16.90` / 统计数基线平齐）；杂货商场窄屏自动切为清爽双行卡告别硬断词；会员卡在 `500–920px` 稳守 2×2 双列；替换深黑激活按钮内的暗色 Emoji 为高对比亮白符号。

### 🇺🇸 English Release Highlights

- **Full-Viewport Responsive Architecture Overhaul (Web Landing + Desktop Studio)**:
  - **Web Landing (`1440 → 1024 → 780 → 430px`)**: Eliminated topbar button squishing/vertical wrapping at `1024px` and `430px`, added `text-wrap: balance` to eliminate orphan characters, removed the standalone mobile ribbon icon spacer, and prevented right-edge clipping on the live 3D preview header.
  - **Desktop & Web Studio (`1280 → 1080 → 900 → 740 → 560px`)**: Lowered desktop minimum window size to **`720×580`** for half-screen multitasking; added 3-tier priority topbar collapsing (zero left clipping artifacts), short-height independent sidebar scrolling, and an automatic **`58px` centered icon rail below `680px`**.
  - **Smart Narrow-Window Pet Auto-Tuck**: Below `1080px` (when the right stage column hides), the 3D pet automatically tucks into a sleek bottom-right expand pill (`展开 3D 舞台`) so prices, cards, and cart buttons are 100% unobstructed; locked single-row Dock toolbar.
  - **Typography & Contrast Polish**: Enforced `lining-nums tabular-nums` globally (zero jumping price figures), clean 2-row narrow Bazaar cards, balanced 2×2 membership cards, and crisp white glyphs on dark active buttons.

---

## [v2.1.0] — 2026-12-24

### 🇨🇳 中文更新说明

- **✨ 付费即巨大质变 · 史诗 3D 形态进化 / 3D 豪华工位舞台 / 桌面双宠同台**：
  - 上线 **4 套史诗 3D 形态变身**（`机甲赛博觉醒形态` 全息目镜+脉冲光翼、`24K 鎏金圣宠形态` 悬浮皇冠+旋转星轨、`星月魔法师形态` 悬浮法杖+魔法阵、`京都樱花温泉形态` 浮世绘樱花轮+头顶小柑橘；单套 `¥3.90–¥5.90` / 4 套全包 `¥12.90`）；
  - 上线 **3 套 3D 立体豪华工位舞台**（`赛博电竞双屏房`、`日落复古咖啡台`、`天文台旋转星球仪`；单套 `¥3.90` / 3 套全包 `¥8.90`）；
  - 上线 **桌面双宠同台伴班**（召唤第 2 只活体副宠陪主宠同屏值班，`¥4.90`）与 **高阶 AI 六重人格包**（`¥2.90`），Ultra 终身版免费含樱花形态 + 日落咖啡台 + 六重人格，**每一项均支持 10 秒实时 3D 试用**。
- **🛒 杂货商场清爽左对齐改版 + 真·购物车一键合并支付**：彻底清理居中杂乱卡片与冗余文案，顶部新增 `🛒 购物车` 常驻条与展开清单抽屉，支持把形态、舞台、主题、音效、特效、琴谱、罐头任意加购并 **一笔支付宝订单原子化合并结算**（后端自动跳过已拥有永久项并同步原子发权/退款回滚）。
- **🐾 萌宠图鉴扩至 36 款网红品种 + 74 件全 3D 衣帽橱窗**：
  - 新增 **7 款网红 3D/2D 活体萌宠**（马尔济斯·糯米球、西高地白梗·棉花糖、边境牧羊犬·卷王、藏狐·淡定哥、龙猫·灰团子、考拉·抱抱树、柯尔鸭·嘎嘎白），全图鉴达 **36 款**（24 款免费起步 + 12 款限定）；
  - 衣帽橱窗由 52 件扩充至 **74 件**，并新增通用 3D 部件渲染引擎（天使翼、发光魔杖、宇航头盔、猫耳耳机、博士帽、全息目镜等全 74 件支持真实 3D 立体穿戴）。
- **💗 V1–V10 长线硬核亲密度中心迁入「档案与亲密度」**：将成长曲线调整为更具含金量的 **V1 (0) → V10 (45,000 XP)** 长线陪伴梯度，增设每日免费互动 30 XP 防刷上限与 **6 条透明获取细则表**，整体置顶于「档案与亲密度」首屏双列清晰展示。
- **🍗 2.38× 超大号 10 味 3D 食物 & 3/4 立体五指 3D 摸头小手**：投喂菜单扩充至 **10 款立体美食**（新增黄金脆皮鸡腿、三文鱼握寿司、草莓糖霜甜甜圈、抹茶舒芙蕾），模型放大至 `2.38×` 并前移至口鼻前方清晰咀嚼掉渣；彻底重塑 **3/4 立体视角 3D 软陶摸头小手**（暖针织袖口 + 金手链 + 清晰分离弯曲五指），精准轻抚宠物头顶。
- **🧭 极简零副标题左侧栏 + 独立「邀请好友」页 + 右栏零越界**：全面移除左侧栏所有副标题小字与硬编码数量词，将「邀请好友」独立成栏并优化为精简排版，动态居中右栏底部 Dock 实现全屏零越界。

### 🇺🇸 English Release Highlights

- **Transformative 3D Upgrades (Epic Evolution Forms, 3D Luxury Desk Stages & Dual Desk Buddy)**: Added **4 animated 3D Evolution Forms** (Cyber Mecha Wings, 24K Royal Halo & Crown, Arcane Starlight Staff, Kyoto Sakura Wheel), **3 3D Desk Stages** (Dual-Monitor Esports Room, Sunset Café Bar, Brass Observatory), **Dual Desk Buddy** (2nd live pet on stage), and **6 Advanced AI Personas** — every item includes a **10-second live 3D trial**.
- **Clean Left-Aligned Bazaar + Atomic Multi-Item Shopping Cart**: Rebuilt the Bazaar into a crisp left-aligned catalog with a sticky `🛒 Cart` bar, expandable drawer, and single-checkout **atomic multi-item Alipay settlement** (`/api/vibe-pay/cart/create` with server-side price validation & automatic deduplication of owned permanent perks).
- **36 Live Pets & 74 Full-3D Wardrobe Items**: Added **7 viral species** (Maltese, Westie, Border Collie, Tibetan Fox, Chinchilla, Koala, Call Duck → **36 total**, 24 free forever) and expanded the wardrobe to **74 items** with full procedural 3D rendering across all 6 slots.
- **Hardcore Long-Term `V1–V10` Bond Center Inside Pet Profile**: Rebalanced bond progression (`0 → 45,000 XP` with a transparent 6-rule earning guide and `30 XP/day` anti-cheese cap) and surfaced the entire `V1–V10` ladder prominently at the top of *Profile & Bond*.
- **2.38× Giant 3D Foods (10 Dishes) & Sculpted 3/4 3D Petting Hand**: Expanded snacks to **10 detailed 3D dishes** (Crispy Drumstick, Salmon Sushi, Strawberry Donut, Matcha Soufflé, etc.) rendered at `2.38×` scale cleanly in front of your pet, plus a resculpted **3/4-angle 3D soft-clay petting hand** with knit cuff, bracelet, and 5 articulated fingers stroking the crown.
- **Subtitle-Free Minimal Sidebar, Standalone Referral Hub & Zero-Overflow Stage**: Stripped all sidebar subtitles, moved *Invite Friends* to its own top-level navigation page, and dynamically centered the right-rail floating Dock with zero left-edge overflow.

---

## [v2.0.5] — 2026-12-24

### 🇨🇳 中文更新说明

- **🍖 真实 3D 零食袋抛投接食 & 3D 软陶小手摸头 + 实时亲密度成长 HUD**：点击投喂不再只是飘表情，而是真实弹出 3D 牛皮纸零食袋、按 6 种立体零食模型抛物线抛出，桌宠抬头追踪、稳稳接食并 3 口大咀嚼掉渣；摸头时出现真实 3D 软陶小手轻抚宠物头顶（同步压扁歪头、害羞腮红与弯眼微笑），并实时弹出 `❤️ +亲密度` 与 `Lv.1 → Lv.10` 升级庆贺进度条。
- **💗 亲密度 Lv.1–Lv.10 逐级真特权解锁体系**：从 Lv.1 到 Lv.10 每升一级均解锁真实可用玩法与装扮——含激光逗宠、高阶钢琴名曲、泡泡纸/水晶八音盒打字音效、樱花/功德+1 敲键粒子特效、奶油甜品屋主题包与 Lv.10 传奇皇冠，养宠越久解锁福利越丰厚。
- **🛍️ 会员与商场全新三栏布局 + 6 大高颜值微付费品类大上新**：
  - 清晰划分为 **「会员订阅 | 杂货商场 | 我的订单」** 三栏；**Ultra 终身版（¥16.90）** 全面扩容至全 9 套氛围主题 + 全 8 款趣味解压打字音效 + 全 6 款敲键全屏粒子特效 + 全 33 首琴谱 + 12 克隆位 + 4 席大房子房契 + 300 次 AI 爪力；Plus 月卡（¥4.90）配 120 次云端 AI 与热门音效/特效体验；
  - **杂货商场** 改版为单条一行清晰货架，每项均支持 **「👁 示例」** 试玩与一键购买：9 套氛围主题（¥1.99 起 / 全包 ¥12.90）、8 款 ¥0.99 趣味解压音效（麻将搓牌/捏泡泡纸/猫咪喵键/复古打字机/8-Bit 吃金币/佛磬等，全包 ¥3.90）、6 款敲键粒子特效（元宝雨/樱花/赛博代码/爱心/锦鲤/功德+1，全包 ¥3.90）、52 件衣帽橱窗 DIY（全包 ¥9.90）、33 首逐音核对琴谱（移除失真旧谱，新增巴赫/勃拉姆斯/蓝色多瑙河/天鹅湖/月光/小夜曲等经典名曲，支持 ¥0.99 单曲买断）以及 ¥0.99/¥1.99 可无限复购的桌宠罐头。
- **🏠 「萌宠同居小屋」活化升级（2–4 人跨屏空间）**：正式更名为「萌宠同居小屋」，新增顶部用途定位条、每只室友宠物独立可点 **「😜 闹一闹」**（弹跳反应+俏皮对话）与 **「✉️ 写信 / 📨 让 TA 回信」** 双向传信，并新增 **「📅 小屋共同日程与提醒」**（喝水/自习/看剧/纪念日，一键触发全体室友宠蹦跳提醒）。
- **🔒 同步码最多绑定 2 台常用设备保护 & 桌面端核心修复**：在「我的订单」上线同步码 2 设备绑定管理（支持查看/移除旧设备、近 30 天限换绑 2 次、一键重置码并立即作废旧设备令牌）；彻底修复 macOS 原生全屏关闭黑屏与返回黑边问题、优化桌面端支付收银台弹窗与 `/pay/go` 直达体验、升级右上角钴蓝流光 **「📌 纯净悬浮」** 旗舰主按钮，并用智能 **「上新了」** 提示替代原侧栏数字角标。

### 🇺🇸 English Release Highlights

- **Real 3D Treat-Bag Toss/Catch/Chew & 3D Soft-Clay Petting Hand + Live Bond HUD**: Feeding now spawns a 3D kraft snack pouch that arcs 6 distinct 3D food models to your gaze-tracking pet for a 3-bite chew with crumbs; petting lowers a sculpted 3D soft-clay hand that strokes your pet's head with synchronized head-squish, blush, and live `Lv.1–Lv.10` bond XP growth bar.
- **Lv.1–Lv.10 Progressive Bond Feature Ladder**: Every level unlocks genuine functional rewards—laser toy, verified piano pieces, bubble-wrap & crystal music-box keystroke sounds, sakura & merit VFX, Cream Bakery theme, and Lv.10 legendary crown.
- **3-Tab Shop Redesign & 6 Expanded Micro-Unlock Categories**: Clean **Memberships | Bazaar | My Orders** tabs with single-row Bazaar items (each with live **Preview** + **Buy**). Expanded to **9 Atmosphere Themes**, **8 Fun Keystroke Sound Packs**, **6 Keystroke Screen VFX Packs**, **52 DIY Wardrobe Items**, **33 Verified Piano Hall Songs** (with `¥0.99` single-song unlock), and repeatable pet treats; **Ultra (`¥16.90` Lifetime)** now unlocks all 9 themes, all 8 sound packs, all 6 VFX packs, all 33 songs, 4-seat dorm deed, and 300 AI credits.
- **Interactive Co-Living Pet House (2–4 Friends)**: Renamed & revitalized with a clear purpose strip, clickable roommate **Poke (`闹一闹`)** animations, targeted two-way **Letters & Replies**, and a **Shared Roommate Schedule & Reminders** board.
- **Max-2-Device Sync-Code Guard & macOS Fullscreen Fix**: Hard 2-device cap per sync code with device management, instant token revocation, and code rotation in My Orders; eliminated macOS native fullscreen close black-screen/border artifacts, upgraded the flagship cobalt-sapphire **Pin to Desktop** button, and replaced the numeric sidebar pill with a smart **New Drop (`上新了`)** badge.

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
