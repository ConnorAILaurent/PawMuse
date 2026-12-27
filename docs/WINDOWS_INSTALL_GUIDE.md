# 在 Windows 上安装 PawMuse 爪语

适用于 Windows 10 和 Windows 11 的 x64 电脑。已有桌宠的用户可以先从系统托盘退出旧版。

## 下载、安装和打开

1. 在电脑浏览器打开[爪语官网](https://pawmuse.feixucoffee.xyz/)，点 **下载 Windows 版**，也可以[直接下载安装包](https://pawmuse.feixucoffee.xyz/downloads/PawMuse-Windows-x64-setup.exe)。在微信等应用内打不开时，请复制官网地址到电脑浏览器。
2. 等下载完成，双击 **PawMuse-Windows-x64-setup.exe**，按安装向导完成安装。官网版本面向当前用户安装，支持简体中文和英文。首次安装请联网。
3. 从桌面或开始菜单打开 **PawMuse**。工作台出现后，在萌宠图鉴选一只桌宠。收起工作台，桌宠就能留在屏幕一角。

安装包内含微软 WebView2 安装引导程序。如果电脑没有 WebView2 运行时，安装向导还需要联网下载运行时。安装时不需要另装 Node.js、Rust 或开发工具。

## 安装遇到问题

| 情况 | 处理办法 |
| --- | --- |
| 下载不完整或显示文件损坏 | 按 Ctrl + J 查看进度。下载完成后核对文件大小和 SHA-256。若不一致，请停止运行，重新从官网下载。 |
| Windows 提示无法验证发布者或阻止运行 | 目前安装包未做商业代码签名。请保留系统安全设置，先使用[网页版](https://pawmuse.feixucoffee.xyz/)。受管设备请联系管理员。 |
| 提示缺少 WebView2，或者窗口打不开 | 先确认网络通畅。可从[微软 WebView2 下载页](https://developer.microsoft.com/microsoft-edge/webview2/#download)获取 Evergreen Runtime，完成安装后再打开爪语。 |
| 找不到工作台 | 检查桌面右下角的系统托盘，展开隐藏图标，右键 PawMuse，选择打开工作台。 |
| 某个窗口不跟手 | 检查暂停、隐私模式和输入权限。受保护的窗口可能限制跨应用互动，请保持原有安全设置。 |

**核对官网安装文件**

打开[当前版本清单](https://pawmuse.feixucoffee.xyz/api/app/version)，找到 downloads 下 winX64 的 sizeBytes 和 sha256。以下命令在安装文件所在文件夹执行。

```powershell
Get-Item .\PawMuse-Windows-x64-setup.exe | Select-Object Name, Length
Get-FileHash .\PawMuse-Windows-x64-setup.exe -Algorithm SHA256
```

校验值一致表示文件与官网清单匹配。代码签名用于验证发布者身份。GitHub 历史安装包可能采用不同的安装方式，核对时请使用与下载渠道相对应的清单。

## 桌面使用

| 入口 | 用法 |
| --- | --- |
| 桌宠底座 | 摸头、喂食、逗玩、抽签，或切换工作、陪看、联弹与小憩。 |
| 伴奏舱 | 用 Alt + Shift + P 进入，按 Esc 退出。 |
| AI 助手与晨报 | 读晨报，按需拆解练习和导出 PDF。 |
| 同居小屋 | 用配对码邀请朋友，互动、打卡和定时递信。 |
| 系统与权限 | 查看输入与隐私设置，选择手动或自动更新。 |
| 系统托盘 | 右键图标可返回工作台、切换模式或彻底退出。关闭主窗可能只会收起工作台。 |

**跨设备同步。** 在已经购买的一端打开会员与商场下的我的订单，复制同步码。在另一台本人设备上粘贴并绑定，核对已购权益。最多绑定本人两台设备。邀请好友用小屋配对码，请勿分享个人同步码。

**隐私与更新。** 桌面端需要响应键鼠事件。共享屏幕时可开启隐私模式，隐藏按键气泡并静音。输入敏感信息时可以暂停或退出应用。更新前请确认重要资料已备份，并保留恢复权益所需的同步码。

**卸载。** 先从托盘退出 PawMuse，在 Windows 设置的应用列表中找到 PawMuse 并选择卸载。若出现清除用户数据的选项，请先确认是否需要保留本地记录。
