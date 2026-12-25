# GPT Mini

GPT Mini 是一个把手机浏览器连接到电脑 ChatGPT 中 Codex 的轻量桥接工具。你可以在手机上发送文字、图片、视频和文件，并同步查看 Codex 的回复过程和结果。

> 📌 **说明**
>
> **重大更新：官方构建版现在支持 macOS 和 Windows。**
>
> macOS 用户下载 DMG 安装包；Windows 用户下载 EXE 安装包，在 Windows 电脑或 Windows 虚拟机内安装使用。
>
> 本仓库也保留开源维护版本，适合有开发能力的朋友自行部署、改造和二次开发。构建版会优先提供最新功能，源码可能不会第一时间同步全部能力。

> [!IMPORTANT]
> **请务必加入 GPT Mini 官方 QQ 群**
>
> **QQ 一群：760669553｜QQ 二群：849855521**
>
> **一群满了请直接加入二群。** 新版本、测试版本、安装包、使用说明以及其他重要消息都会在群内发布，请大家一定要进群，避免错过更新和通知。

## 🐛 反馈 Bug / 提建议

遇到问题或有建议？**[→ 点这里提交反馈](http://47.110.74.238/codex-mini-feedback/)** —— 发一张截图 + 写一段话，开发者会直接看到并处理；也可以加 **QQ 群：一群 760669553｜二群 849855521（一群满员请加二群）**。

## 当前发布版本

- 版本：v5.12.0（macOS / Windows）；Android v2.0.3
- 🍎 **Mac · Apple 芯片（M 系列）** → [GPT Mini v5.12.0（Apple Silicon 版）](https://github.com/CoimgRain/Codex-Mini/releases/download/codex-mini-v5.12.0/GPTMini_v5.12.0_macOS_AppleSilicon.dmg)
- 💻 **Mac · Intel 芯片（x86）** → [GPT Mini v5.12.0（Intel Mac 版）](https://github.com/CoimgRain/Codex-Mini/releases/download/codex-mini-v5.12.0/GPTMini_v5.12.0_macOS_Intel.dmg)
- 🪟 **Windows（10 / 11，64 位）** → [GPT Mini v5.12.0（Windows 版）](https://github.com/CoimgRain/Codex-Mini/releases/download/codex-mini-v5.12.0/GPTMini_v5.12.0_Windows_Setup.exe)
- 🤖 **Android 手机专用（v2.0.3 · 通用 WebView 版）** → [GPT Mini Android v2.0.3（通用 WebView 版）](https://github.com/CoimgRain/Codex-Mini/releases/download/codex-mini-v5.12.0/GPTMini_Android_v2.0.3.apk)
- 图文安装说明：[macOS 版（PDF）](docs/Codex%20Mini%20Mac%20%E5%AE%89%E8%A3%85%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.pdf) ｜ [Windows 版（PDF）](docs/Codex%20Mini%20Windows%20%E5%AE%89%E8%A3%85%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.pdf)
- Release 页面：[codex-mini-v5.12.0](https://github.com/CoimgRain/Codex-Mini/releases/tag/codex-mini-v5.12.0)
- 安装方式：macOS 拖入「应用程序」；Windows 双击安装；Android 在手机上安装 APK。

> ⚠️ **5.3.0 外网入口已从 HTTP 升级为 HTTPS**
>
> 升级电脑端后，请重新扫描二维码或重新复制完整网址。iPhone / iPad 上旧的主屏幕 Web App 建议删除后，用新的 HTTPS 网址重新添加；也可以把旧网址开头的 `http://` 手动改为 `https://`。后续 HTTP 入口可能逐步停用，继续使用旧地址可能无法连接。

### 最新版 V5.12.0（Mac / Windows）

#### 🆕 新增

- **Dot 活动与文件面板**：支持同步当前助理的活动状态、项目详情和文件入口，直接在手机查看。（Mac / Windows 通用）
- **Dot 图文与交互资源**：支持图片、文件发送与回显，网站、图片预览和官方交互卡片可直接打开；同步原生已读状态与回复通知。（Mac / Windows 通用）
- **普通线程预测输入**：桌面显示下一句建议时，可在手机点击或使用 Tab 将建议填入草稿，由你决定是否发送。（Mac / Windows 通用）
- **圣诞主题**：新增可随时关闭的雪景，固定胶囊与部分气泡呈现立体积雪；支持设备运动产生风雪效果、减少动态效果设置。（Mac / Windows 通用）

#### ⚡ 优化

- **Dot 会话快显**：优先显示同一助理已确认的缓存消息、头像与活动列表，后台刷新，减少每次打开的等待。（Mac / Windows 通用）
- **统一身份与主题**：名称、头像和近期回复预览同步；消息气泡、发送按钮随助理主题配色，侧栏展开时适当压暗，收起恢复。（Mac / Windows 通用）
- **液态玻璃侧栏**：活动/文件采用连贯展开的头像胶囊与滑块、原路收回，优化文字对齐、状态图标与折叠屏布局。（Mac / Windows 通用）
- **普通线程原生发送**：文字和图片优先使用原生消息接口并核对完整内容及回执；保留原有排队与任务隔离。（Mac / Windows 通用）

#### 🐛 修复

- 修复电脑 Dot 中已有纯文字草稿时，手机无法发送新消息的问题：安全暂存旧稿，核对发送后恢复；无法无损恢复的附件或复杂草稿保留不动。（Mac / Windows 通用）
- 修复 Dot 较长聊天中离屏消息漏读、图片或链接无法打开、右侧面板未展开时无法同步的问题。（Mac / Windows 通用）
- 修复从手机发送图文消息时，部分原生准备结果被误判为不完整的问题；未确认回执不自动重复发送。（Mac / Windows 通用）
- 修复手机侧栏收起手势失效、顶部助理名称未对齐和消息图片在玻璃侧栏后没有正确压暗的问题。（Mac / Windows 通用）

### GPT Mini V5 重大更新总览

- **适配最新 ChatGPT / Codex 合并客户端**：Mac 与 Windows 均可继续启用受控 GPT，线程、模型、推理和工具过程均按新版客户端适配
- **产品正式更名 GPT Mini**：新 App、安装包、控制面板和手机端统一品牌，覆盖升级时保留原有授权、设置、线程和访问信息
- **全新液态玻璃界面**：顶部状态、线程列表、输入区、菜单和设置面板重新统一，同时优化 iPhone、iPad 和电脑浏览器布局
- **移动控制体验全面升级**：线程切换、历史缓存、工具胶囊、模型/推理/快速模式、配额圆环、附件预览和待发送队列均完成一轮系统优化

### 历代大版本回顾

- **V4**：建立全 CDP 控制链路，补齐附件、设置、SSH 远程线程、Windows 安装包和多平台发布流程
- **V5**：以合并后的 ChatGPT / Codex 客户端为新基线，完成 GPT Mini 品牌、液态玻璃 UI、完整状态面板和 Mac / Windows 后端能力对齐

## 界面预览

<p>
  <img src="assets/screenshots/preview-thread-list.png" alt="GPT Mini 手机线程列表" width="220" />
  <img src="assets/screenshots/preview-chat.png" alt="GPT Mini 手机聊天同步" width="220" />
  <img src="assets/screenshots/mobile-reasoning-menu.png" alt="GPT Mini 推理模式菜单" width="220" />
</p>

<p>
  <img src="assets/screenshots/ipad-layout.png" alt="GPT Mini iPad 横屏布局" width="720" />
</p>

## 加入交流群

- QQ 一群：**760669553**
- QQ 二群：**849855521**

购买 Max（永久）会员，请进群联系群主；购买及使用中有任何问题，也可以进群交流。一群满员时请加二群。

## Windows 版本

官方 Windows 安装包已经随最新 Release 一起发布，文件名是 `GPTMini_v5.12.0_Windows_Setup.exe`。Windows 版支持在 Windows 桌面环境中运行 GPT Mini 控制面板，并保留手机网页控制、线程列表、CDP 受控 Codex、局域网访问、Pro 外网入口和一键自动更新等核心能力。

## Android 版本

Android 手机专用安装包来自独立仓库的最新 Release，本次文件名是 `GPTMini_Android_v2.0.3.apk`。这是不绑定 CPU 架构的轻量系统 WebView 版本，可直接下载 APK 到安卓手机安装；桌面端仍需在自己的 Mac 或 Windows 电脑上运行 GPT Mini。

社区项目 [atuizz/codex-max](https://github.com/atuizz/codex-max) 仍可作为另一个 Windows 方向参考。

## 安装与使用

1. 按系统下载对应的 `GPTMini_v5.12.0_macOS_AppleSilicon.dmg`、`GPTMini_v5.12.0_macOS_Intel.dmg`、`GPTMini_v5.12.0_Windows_Setup.exe`；安卓手机用户下载 `GPTMini_Android_v2.0.3.apk`
2. macOS 安装前完整删除旧 `Codex Mini Beta.app`，建议用第三方卸载工具清理旧 App、旧 LaunchAgent 和旧运行目录
3. macOS 打开 DMG，把 `GPT Mini.app` 拖到 `Applications`；Windows 直接运行 EXE 安装；Android 下载 APK 后按系统提示安装
4. 打开 GPT Mini
5. 从控制面板重新扫描二维码或复制新的 HTTPS 完整网址；不要继续沿用旧的 HTTP 外网地址
6. 同一 Wi‑Fi 下会优先使用局域网加密直连；离开局域网后自动回退 Pro 公网线路
7. iPhone / iPad 如已添加旧主屏幕 Web App，请删除旧图标后用新的 HTTPS 网址重新添加

## 添加到主屏幕

iPhone 上先用新的 HTTPS 完整网址打开 GPT Mini；如果桌面已有旧 HTTP Web App，请先删除旧图标，再按下面三步重新添加：

1. 点浏览器底部或菜单里的“分享”
2. 如果没看到“添加到主屏幕”，先点“查看更多”
3. 点“添加到主屏幕”，之后从桌面图标打开 GPT Mini

> 第一次使用时，macOS 可能需要给 ChatGPT 或 GPT Mini 相关自动化操作授予辅助功能/自动化权限，否则无法把手机输入粘贴并发送到 ChatGPT 中的 Codex。

<p>
  <img src="assets/install/add-to-home-step-2.jpg" alt="第 1 步：点击分享" width="220" />
  <img src="assets/install/add-to-home-step-3.jpg" alt="第 2 步：点击查看更多" width="220" />
  <img src="assets/install/add-to-home-step-1.jpg" alt="第 3 步：添加到主屏幕" width="220" />
</p>

## 当前版本实现原理

GPT Mini 不是云端聊天服务，真正的 Codex 登录状态、线程切换、输入和回复读取都发生在你自己的电脑上。

核心流程：

1. 电脑上由 GPT Mini 管理本地服务
2. 手机网页把文字或附件发送到这台电脑
3. 本地服务通过 CDP 控制 ChatGPT 中的 Codex，把内容发送到当前线程
4. 本地服务读取 Codex 会话状态和回复，并同步回手机网页
5. 同一 Wi‑Fi 优先走局域网入口；开启 Pro 后可走外网中转入口

## 本地免费与 Pro 会员

- 本地局域网功能永久免费：手机和电脑在同一个 Wi‑Fi / 局域网下即可使用
- Pro 会员解锁外网入口：通过服务器中转连接自己的电脑，不在同一个 Wi‑Fi 下也可以使用
- 当前支持 7 天免费试用、月度、季度和年度计划
- 购买 Max（永久）会员请加入 QQ 群联系群主；购买及使用问题也可进群咨询
- Pro 激活后请重新复制新的外网入口到手机上；旧的局域网入口只适合同一网络下使用

## 服务器中转与隐私安全

GPT Mini 的设计原则是：用户自己的电脑为主，服务器只做必要中转。

- Codex 登录状态、线程内容和本机访问令牌都保存在用户自己的电脑上
- 外网入口只把手机请求转回对应用户的电脑，不提供管理员远程打开用户电脑或查看线程的入口
- Pro 授权使用设备绑定和签名校验
- 请不要把自己的访问链接、令牌或电脑隐私信息发给陌生人

## 注意事项

- 请确保电脑上已经安装并登录最新 ChatGPT（内含 Codex）
- 请保持 ChatGPT 中的 Codex 可正常使用
- 请不要把自己的访问链接、令牌或电脑隐私信息发给陌生人
- 当前 V5.x 采用全 CDP 控制方案；如果你使用 Codex++ 或其他 CDP 工具，请只保留一个，避免冲突。安装前请彻底删除旧 Codex Mini Beta，旧残留可能导致无法启用受控 Codex。欢迎进群反馈

## 源码说明

本仓库提供 GPT Mini 的开源维护版本，适合希望自行部署、接入自己的服务器或进行二次开发的用户。

如果你更希望开箱即用，或者想优先体验最新功能，建议直接下载 Releases 中的 DMG 构建版。构建版会持续维护，部分新功能可能会先在构建版中发布，再逐步同步到开源版本。

## License / 授权

GPT Mini is **source-available for non-commercial use only**. You may read, fork, modify, and publish derivative works for personal, educational, research, evaluation, and other non-commercial purposes.

Commercial use requires prior written authorization from the author. Without authorization, you may not sell this project, operate a paid hosted/SaaS/relay service based on it, charge for deployment or maintenance, resell access, or otherwise monetize this project or derivative works.

If you fork, modify, redistribute, or publish a derivative work, you must keep clear attribution to the original project and author: **GPT Mini by [CoimgRain](https://github.com/CoimgRain)**, with a link to the original repository: https://github.com/CoimgRain/Codex-Mini

This is not an OSI-approved open source license because it restricts commercial use. See [`LICENSE`](./LICENSE) for the full terms.

中文说明：GPT Mini 仅允许个人、学习、研究、评估等非商业用途使用。允许 fork、修改和继续公开发布，但必须保留对原项目和作者的清晰署名：**GPT Mini by [CoimgRain](https://github.com/CoimgRain)**，并附上原项目链接：https://github.com/CoimgRain/Codex-Mini。未经作者事先书面授权，不得用于商业服务、付费托管、SaaS、中转服务、代部署收费、转售访问权或其他商业化用途。
