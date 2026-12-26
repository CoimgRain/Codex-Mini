# Changelog

## v5.12.1 - 2026-12-27

### 🆕 新增

- **提问卡可以跳过**：不想回答时，单题点「跳过」，多题点「跳过整组」。不会替你选择默认答案，也不会发送已填写的草稿。只是想晚点回答，仍可点右上角收起。（Mac / Windows 通用）

### ⚡ 优化

- **引导更顺手**：任务运行时，可以用输入框上方的绿色箭头补充要求，也可以把已排队的消息直接引导到当前任务。等待电脑确认时保留内容，避免重复发送。（Mac / Windows 通用）
- **小助手通知**：连接支持该功能的手机端后，Dot 新消息可显示小助手头像。首次连接和回到前台时会重新同步头像。（Mac / Windows 通用）
- **冬日界面**：输入框和消息气泡上的积雪更贴合圆角，打开、收起小助手面板时，积雪也会跟着移动。（Mac / Windows 通用）

### 🐛 修复

- 修复点击排队消息的「引导」后，消息仍留在队列里、直到当前任务结束才发送的问题。（Mac / Windows 通用）
- 修复手机上按下引导按钮时恰逢队列刷新，点击偶尔失效或输入框重新抢回焦点的问题。（Mac / Windows 通用）

## v5.12.0 - 2026-12-26

### 🆕 新增

- **Dot 活动与文件面板**：支持同步当前助理的活动状态、项目详情和文件入口，直接在手机查看。（Mac / Windows 通用）
- **Dot 图文与交互资源**：支持图片、文件发送与回显，网站、图片预览和官方交互卡片可直接打开；同步原生已读状态与回复通知。（Mac / Windows 通用）
- **普通线程预测输入**：桌面显示下一句建议时，可在手机点击或使用 Tab 将建议填入草稿，由你决定是否发送。（Mac / Windows 通用）
- **圣诞主题**：新增可随时关闭的雪景，固定胶囊与部分气泡呈现立体积雪；支持设备运动产生风雪效果、减少动态效果设置。（Mac / Windows 通用）

### ⚡ 优化

- **Dot 会话快显**：优先显示同一助理已确认的缓存消息、头像与活动列表，后台刷新，减少每次打开的等待。（Mac / Windows 通用）
- **统一身份与主题**：名称、头像和近期回复预览同步；消息气泡、发送按钮随助理主题配色，侧栏展开时适当压暗，收起恢复。（Mac / Windows 通用）
- **液态玻璃侧栏**：活动/文件采用连贯展开的头像胶囊与滑块、原路收回，优化文字对齐、状态图标与折叠屏布局。（Mac / Windows 通用）
- **普通线程原生发送**：文字和图片优先使用原生消息接口并核对完整内容及回执；保留原有排队与任务隔离。（Mac / Windows 通用）

### 🐛 修复

- 修复电脑 Dot 中已有纯文字草稿时，手机无法发送新消息的问题：安全暂存旧稿，核对发送后恢复；无法无损恢复的附件或复杂草稿保留不动。（Mac / Windows 通用）
- 修复 Dot 较长聊天中离屏消息漏读、图片或链接无法打开、右侧面板未展开时无法同步的问题。（Mac / Windows 通用）
- 修复从手机发送图文消息时，部分原生准备结果被误判为不完整的问题；未确认回执不自动重复发送。（Mac / Windows 通用）
- 修复手机侧栏收起手势失效、顶部助理名称未对齐和消息图片在玻璃侧栏后没有正确压暗的问题。（Mac / Windows 通用）

## v5.11.3 - 2026-12-22

### 🆕 新增

- **套餐起价预览**：任务列表顶部的官方代充入口现在直接显示起价，窄屏下也能一眼看到。（Mac / Windows 通用）

### ⚡ 优化

- **任务列表**：保留玻璃效果，聊天里有白底图片时也能看清任务名称、分组和时间。收起列表时画面平滑恢复，减少闪亮。（Mac / Windows 通用）
- **折叠屏布局**：官方代充入口改为单行，圆角跟随侧栏调整。金色丝带在入口移出屏幕时暂停，开启「减少动态效果」后保持静止。（Mac / Windows 通用）

### 🐛 修复

- 修复任务运行时点击绿色弯箭头没有反应的问题。现在可将文字直接引导到当前任务，白色发送箭头仍用于排队。多线程模式下只发送对应输入框的内容。（Mac / Windows 通用）
- 修复手机输入框上方工具进度标签的底边偶尔被裁掉的问题。（Mac / Windows 通用）

## v5.11.2 - 2026-12-20

### 🆕 新增

- **Dot 会话**：从任务列表进入 Dot，在原来的聊天区查看历史、回复消息和派发任务。（Mac / Windows 通用）
- **官方代充**：电脑控制中心和手机任务列表的 Dot 上方都可直达商城。代充卡片改为 ChatGPT 五档，Pro 50X 标注赠送 GPT Mini 永久会员。（Mac / Windows 通用）
- **菜单栏额度**：可在图标旁显示本周剩余额度百分比。（仅 Mac）

### ⚡ 优化

- **手机提问**：提交后先收起卡片，再核对电脑端回执。明确未发出时恢复原稿，结果不确定时不会自动重复提交。（Mac / Windows 通用）
- **手机交互**：改进发送、停止、排队和附件预览的反馈，切换任务、刷新及发送失败时更好地保护草稿。（Mac / Windows 通用）
- **长对话**：按需读取历史，翻页时保持阅读位置，减少重复加载。（Mac / Windows 通用）

### 🐛 修复

- 修复已在电脑回答或已结束的提问仍停留在手机、刷新后重复出现的问题。（Mac / Windows 通用）
- 修复 Dot 历史只显示自己的消息、部分长对话压缩后记录不全的问题。（Mac / Windows 通用）
- 修复多线程选择时一次点击勾选后又取消，以及“持续”推理档挤成圆形的问题。（Mac / Windows 通用）

## v5.11.1 - 2026-12-05

### 🆕 新增

- **附件在线预览扩展**：聊天里的文档、表格、代码、影音、压缩包、电子书和三维模型都能直接预览，压缩包按文件列表展示并支持分页。（Mac / Windows 通用）
- **Mac 离线附件转换**：已授权的线程附件可以在本机只读转换，带资源上限保护，文件内容不外传。（仅 Mac）

### ⚡ 优化

- **展开双屏聊天体验**：首次展开不再空白，先恢复正文再校准队列与历史；横屏边缘渐隐不再被侧栏截断，竖屏底部多余横带已去掉。（Mac / Windows 通用）
- **附件与 Markdown 显示**：本地图片、文件引用和代码块在聊天中的显示更准确。（Mac / Windows 通用）
- **应用内更新与日志读取**：Mac 更新检查更稳定，日志尾部读取限制长度，长日志不再拖慢界面。（仅 Mac）

### 🐛 修复

- 修复带图消息在桌面端拖拽发送失败：改用原生图片提交并核对发送回执。（Mac / Windows 通用）
- 修复已回答的提问仍提示失败或重复派发：按原卡完整回答核对桌面回执。（Mac / Windows 通用）
- 修复历史里出现重复发送气泡：按消息身份和出现次数配对，保留真正重复发送的内容。（Mac / Windows 通用）
- 修复迟到回复挂到新一轮、长消息归属错误：按线程和轮次确认终态。（Mac / Windows 通用）
- 修复被明确拒绝的临时发送气泡残留在列表里：撤回临时气泡并与 GPT 权威历史对齐。（Mac / Windows 通用）

## v5.11.0 - 2026-11-19

### 🆕 新增

- **立即发送补充内容**：任务运行时，长按发送键可把补充内容直接插入当前任务，也可以继续排队。（Mac / Windows 通用）

### ⚡ 优化

- **提问与回答分开显示**：待回答时使用可操作的卡片，回答后聊天里只留「已回复提问」和你的选择，不再重复整组选项。（Mac / Windows 通用）
- **待发送列表**：展开后最多显示约四条，更多内容可以滚动查看；切回对话时同步最新状态。（Mac / Windows 通用）

### 🐛 修复

- 修复队列交接时偶尔多出一条「正在发送」用户消息、看起来像多发了一次的问题；用户手动输入相同文字不受影响。（Mac / Windows 通用）
- 修复带图提问偶尔漏显，以及新问题误接上一轮回复的问题；聊天中的本地图片引用可直接预览。（Mac / Windows 通用）

## v5.10.2 - 2026-11-12 (revised packages; originally released 2026-11-11)

- Fixed model switching failing or not reflecting the selected model in existing tasks. (Mac / Windows)
- Fixed reasoning levels failing to load or switch, including inconsistent labels for the highest levels. (Mac / Windows)
- Rebuilt the Mac and Windows packages with these fixes while retaining version 5.10.2. Users already on 5.10.2 should download and reinstall this revision; same-version revisions do not trigger an upgrade prompt.
- Improved question replies in the chat history: readable question-and-answer bubbles replace internal tags and metadata, including copied text and restored history.
- Centered question dialogs in the visible page area, with keyboard-aware positioning, scrollable long content, and clearer light-mode text.
- Fixed the composer being covered by the keyboard on newer iOS browsers and short or folded-screen layouts.
- Fixed missing asynchronous questions, unrelated follow-ups being treated as answers, and older answered questions reappearing.
- Fixed option replies being sent through the free-text path, old submissions hiding newer questions, and repeated questions not refreshing their identity.
- Rejected outdated question submissions with an accurate message instead of reporting success.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.

## v5.10.1 - 2026-11-03

- Fixed desktop questions not appearing on the phone on newer desktop builds: those builds moved to a different question mechanism that no longer keeps a pending request to read, so the old logic matched nothing and the question card never showed.
- Fixed the question card appearing but being unselectable, with submitting reporting a send failure: answers are now submitted by clicking the same option on the desktop's question card, which submits automatically for single-choice questions. Multi-select ticks each option then presses submit; the in-card text field is only used when you type your own answer.
- Fixed option clicks not confirming their result: every click now verifies that the card actually changed, and reports a clear failure instead of claiming success when nothing happened.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.


## v5.10.0 - 2026-10-30

- Added end-to-end encryption (E2EE v1): chat messages and attachments can now travel over an encrypted channel between the phone page and the desktop. Settings shows the current state, algorithm, key fingerprint, and remaining session time. Enabling it warns about the trade-off: attachment uploads get slower and streaming text preview is turned off.
- Added an encryption-status chip on the desktop connection row, refreshed automatically by polling. It uses the app's standard blue so it is clearly distinct from the green connection state.
- Added support for desktop blocking questions: when the desktop app asks a question, the phone now receives it and can answer it in sync with the desktop.
- The encryption settings detail panel now shows the algorithm, key fingerprint, and remaining session time, with the computer fingerprint moved above the notes for a clearer reading order.
- Improved the copy shown before encryption is enabled so the trade-off is stated up front instead of being discovered afterwards.
- Fixed model switching on desktop builds from 26.1023 onwards: the newer desktop replaced the official app-server manager with a proxy facade, which the old detection could not recognize, so the model catalog and reasoning levels failed to load and the model menu collapsed to the single current model.
- Fixed the model chip turning grey with a long garbled name: the same desktop version changed the composer footer tiers to English, and the parser treated the whole string as a model name.
- Fixed questions raised by the desktop being invisible on the phone and the task appearing stuck: the newer desktop made the pending-request read call asynchronous and the old code read an empty list. Also fixed the failed answer submission and a leftover question card that blocked the send button.
- Fixed Plan / Goal mode switching always reporting failure: the newer desktop moved the mode indicator into a small label inside the composer, so switching actually succeeded but was never confirmed.
- Fixed "clear project button not found" when starting a new conversation: the official "don't work in a project" entry was renamed to English and the matcher did not cover it.
- Fixed the desktop still showing encryption as enabled after it was switched off.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.


## v5.9.3 - 2026-10-21

- Fixed a bug where many historical tasks disappeared from the task list: newer desktop builds store older conversation records in a compressed form, and the app previously read only uncompressed ones, so whole projects could show 0 tasks. Both forms are now read transparently, restoring the list, titles, history detail, and run status.
- Fixed the phone task list occasionally falling back to an incomplete list after a desktop update: added compatibility with the newer desktop build's CLI component location so a failed lookup no longer silently degrades the list.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.

## v5.9.2 - 2026-10-20

- Added in-app referral rebates: the membership card now has a “推广好礼” entry that opens your own surprise code. When a friend activates a paid plan with it you earn 5% of the order amount and the same extra days they get (monthly +6, quarterly +18, annual +73; a lifetime purchase gives you +90 days).
- Added a referral panel: your own code, one-tap copy of the code or a ready-made invite text, referred heads, total / paid / available rebate, bonus days, and a per-order breakdown. Withdraw from ¥10 by contacting support on QQ.
- The membership activation field now accepts surprise codes as well as activation codes.
- Surprise codes must be redeemed within 24 hours of activating the membership, and a device cannot redeem its own referral code (enforced by the license server).
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.

## v5.9.1 - 2026-10-16

- Added a surprise-code redemption celebration dialog with a gift-purple theme (gift-box badge, purple confetti, shimmer); stacked time shows a "+N days" badge and Max traffic upgrades show a "100GB/month" badge.
- Fixed a bug on current desktop builds where a disabled send button (for example while a brand-new task's workspace is still loading) could accidentally hit the dictation button; it now clearly reports "send button unavailable, try again later".
- Fixed a leftover "/" and command menu in the composer after switching models in a blank new conversation: every switch now force-clears the input box and closes the command menu, on both success and failure.
- Fixed switching the reasoning level to the top tier always failing on current desktop builds (the menu shows it as "Max").
- Unified the Max relay-traffic display to 80GB/month across the control panel and the web pages.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.

## v5.9.0 - 2026-10-15

- Membership codes now stack: redeeming a code on a device with an active membership extends the existing expiry date and keeps the higher tier (an annual member redeeming a monthly card gets +30 days; any tier redeeming a Max code upgrades to lifetime right away).
- Added an activation success dialog: activating, renewing, or upgrading shows an animated result card with the product and expiry date; Max lifetime uses a gold theme.
- Redeeming a code on a device that is already Max now reports that the code was not consumed, so it can be used on another device; transient license-server connection hiccups are retried once automatically.
- Phone web page: the attachment preview is now a centered glass dialog card with return/download at the bottom, and attachment downloads show a progress bar with percentage; chat attachment row icons now match the preview dialog's colored document icons.
- Fixed a false project-picker overlay (which could also steal keyboard focus) when creating a new regular conversation on current desktop builds.
- Fixed a risk of double-stacking when the same license code was submitted twice.
- Windows control panel: activation results now show the server details (days added, new expiry date), and the crown icon in the Max gold dialog is properly centered.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.

## v5.8.9 - 2026-10-12

- Added a "7-day trial" capsule to the membership purchase row in the control panel: click it to start the free 7-day Pro trial; it shows "already active" once a membership is on.
- Fixed the membership header showing "Pro membership" on a fresh, unactivated install: it now shows a grey "Regular member" until a membership is activated.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.

## v5.8.8 - 2026-10-12

- Redesigned the membership panel payment area: a single row of frosted-glass capsules (membership purchase, benefits comparison, WeChat/Alipay support, Pro monthly/quarterly/yearly, Max lifetime) on a live pixel-glow background with a cursor-following highlight.
- Added a Pro/Max benefits comparison dialog: 14 benefit rows, per-tier relay quota breakdown, "?" hover/tap explanations, and a direct purchase entry.
- Fixed desktop sends that could wait for a long time (spinner) after GPT Mini's guided setup: residual idle schedulers are cleaned up and the send path is aligned with the native queue coordinator.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.

## v5.8.7 - 2026-10-10

- Fixed desktop sends that could hang on the loading spinner: GPT Mini's background work against the official Codex window was cut back (title-status polling dropped from 900ms to 2s, and a broken bridge reuse check no longer rebuilds by re-walking the whole interface tree on every request).
- The controlled Codex launch no longer forces native window occlusion detection off, so Codex stops repainting at full speed while it is covered by other windows.
- Fixed the new-chat entry not being detected on current desktop builds where it is labelled "新聊天" (new chat).
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.

## v5.8.6 - 2026-10-08

- Fixed the false "creation failed" message when starting a new task: GPT Mini now only reports a failure when the task really was not created, and the phone page no longer asks you to retry something that already succeeded.
- Fixed the model capsule staying empty right after a new blank task was created; the current model and reasoning level now resolve immediately.
- Fixed the model menu collapsing to the single active model when `model_catalog_json` used a relative path: relative catalog paths now resolve against `~/.codex/` (or `CODEX_HOME`) instead of the process working directory.
- The task-list section refresh is much faster: a forced refresh only invalidates aggregate caches instead of re-reading every session file (about 3s down to 0.05-0.2s locally, about 0.5s through the hosted entry).
- Added relay wallet balance on the phone page: when the active model belongs to a TApi / AccSite relay, the top ring shows the wallet balance as an integer and the panel only shows that wallet balance instead of official hourly/weekly quotas.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.

## v5.8.5 - 2026-09-29

- Fixed Windows backends that could stop saving their local state after the first write: saved device connections, pinned or archived threads, appearance and notification settings could be lost again after a restart.
- Fixed the phone-side multi-device list being wiped when a Windows computer is the main device, which forced users to re-add every computer.
- Fixed 7-day trial and license-code activation on Windows binding to a device identity that was never persisted, which made activation appear to fail or come back unactivated after a restart.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.

## v5.8.4 - 2026-09-28

- Desktop installs now default to the hosted push gateway: completion notifications and Live-Activity updates work without any per-machine key or configuration file.
- Fixed phones losing Live-Activity refreshes in the background when connected to a computer that had no push configuration.
- Self-hosted deployments that provide their own APNs key keep using the local direct path, and the gateway can be disabled explicitly.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.

## v5.8.3 - 2026-09-27

- Centralized Apple push delivery: completion notifications and Live-Activity updates for macOS and Windows now go through the hosted relay, so the APNs signing key is no longer distributed to user machines.
- Windows builds now support the same background completion notifications and Live-Activity updates as macOS.
- Push delivery automatically falls back between APNs sandbox and production environments per device token.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.

## v5.8.2 - 2026-09-27

- Long threads open faster: status and chat history are now fetched in one request (556ms to 367ms; a cold 92MB thread went 1414ms to 601ms through the hosted entry).
- Idle refresh is much cheaper: unchanged sessions skip re-parsing entirely (326ms to 1.7ms desktop-side, 34KB to 0.2KB transferred).
- Large threads read faster: only the needed tail window is parsed (91MB thread 236ms to 100ms).
- Bubble images now load as thumbnails (5.70MB to 242KB, about 23x less data); opening full size still serves the original, and thumbnails are cached locally.
- History images load as they enter the viewport (at most two at a time) and scrolling up prefetches the previous page, so browsing long threads feels instant.
- The hosted test page revalidates with ETag/304, so cold reloads no longer re-download about 240KB.
- Added a per-request timing overlay (`&perf=1`) on the phone page.
- Fixed attachments evicted by iCloud stalling about six seconds and then failing; they now return a clear message in 0.4 seconds.
- Improved hosted relay behavior on mobile networks: request priority keeps status polling ahead of large media downloads.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.

## v5.8.1 - 2026-09-26

- Added OpenCode Go quota support to the quota panel: three tiers plus expiry, resolved by provider key ownership.
- Added provider brand badges to the model menu so the active model is recognizable at a glance.
- Composer stats now report decoding speed and cache-hit rate per latest round, so switching models no longer dilutes the numbers.
- The Mini capsule now follows the redesigned Codex title button and hides together with the sidebar.
- Extended the Live-Activity completion dwell time to 60 seconds and made background progress reminders silent.
- Fixed the newest reply being rendered twice: history merge matches the body with memory-quote blocks stripped and replaces the streaming node.
- Fixed duplicated commentary on the A1 page and double-counted OpenCode Go fallback rows.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.

## v5.8.0 - 2026-09-25

- Added GLM Coding Plan usage to the quota panel: remaining quota and expiry display for third-party model usage.
- Added background Live-Activity-style process reminders: progress stays visible while tasks run in the background.
- Locked the Mac build minimum system version to macOS 13.0 on both architectures so overlay installs no longer fail to launch.
- Hardened third-party model commentary display: no longer overwritten by internal reasoning, preserved across history refresh, no cross-talk between rounds.
- Fixed controlled-GPT being killed and restarted on new launch events.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.

## v5.7.6 - 2026-09-19

- Added "Method 2: Alipay" payment entry to the membership panel with a blue QR-payment button (Pro monthly 6 / quarterly 13 / yearly 49 CNY, Max lifetime 99 CNY, with a discount badge) and a three-point confirmation before showing the payment QR poster.
- Added the Alipay payment listener agent and dual-channel order cards in the operations dashboard.
- Fixed the web-payment title clashing with the button color; the title is now gold.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.


## v5.7.5 - 2026-09-17

- Fixed intermittent "CDP Runtime.evaluate timeout" when creating a new thread by budgeting each lookup/confirmation step separately with diagnostic context.
- Fixed a failed anchor-thread switch blocking project-scoped new-thread creation; anchor failures no longer abort the flow.
- Fixed the mobile history view getting stuck prompting "scroll up again" when the local window page was empty: it now reloads the latest page automatically.
- Added a payload guard to the Mac build: the build fails if non-runtime directories (e.g. the iOS project) leak into the app payload or the payload exceeds the size limit.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.


## v5.7.4 - 2026-09-16

- Account expiry now reads the official subscription end date from the local login credentials instead of a manually entered value, and follows official refreshes automatically.
- Folded the Windows token-binding conflict self-heal (state hash history, 409 rollback recomputation, conflict exposure in health) into the shared baseline.
- Fixed the mobile slash-command menu text being cut off after a desktop description class change prevented title/description splitting.
- Fixed the top-bar model/reasoning capsules being blown out by long relay-provided strings; the server no longer forwards multi-tier strings as model names and capsules truncate safely.
- Fixed GPT-6 Astra showing as "6-Astra", garbled top-bar text, and unconfirmed switches by adapting to the new desktop footer text format.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.


## v5.7.3 - 2026-09-09

- Added an account details card on mobile web showing account email, plan, expiry date, and 5-hour/weekly quota bars; the bottom capsule now has a three-segment layout with account details, expiry, and official recharge entries.
- Exposed account email and expiry data from desktop backends to power the web account details view.
- Polished the mobile bottom capsule, account details card, and recharge card with cascading open animations, outside-tap dismissal protection, and a dedicated glass close button.
- Fixed the intermittent "clear project button not found" error when creating a new thread on Windows by adding text-match and project-menu fallbacks with on-screen diagnostics.
- Fixed a leftover legacy function call in the above fallback flow that could throw at runtime.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.


## v5.7.2 - 2026-09-09

- Added a stats strip under the mobile composer showing output speed, cache hit rate, and input/output token usage with a settings toggle.
- Added level sliders for the top-bar capsule height and vertical offset in mobile settings.
- Stabilized history paging while a thread is running: pagination is anchored to the first-load snapshot so pages no longer drift into overlaps or gaps.
- Fixed a new thread's first message occasionally not being adopted, leaving model menus unselected.
- Fixed the same user message appearing twice in long conversation history when it was recorded in both event formats.
- Fixed duplicate messages rendered at page boundaries when scrolling up through history.
- Fixed model, reasoning, and speed mode switching pulling the desktop GPT app to the foreground.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.


## v5.7.1 - 2026-09-08

- Added scroll-up pagination to the mobile thread view, so older messages in long conversations can be loaded continuously instead of stopping at the first screen.
- Optimized long-conversation history paging: loading older messages now prepends only the new page instead of rebuilding the whole window, with prefetching as you approach the top.
- Optimized thread switching so the desktop GPT app stays in the background instead of repeatedly jumping to the foreground.
- Fixed archived conversations occasionally remaining in the list due to a missing archive confirmation receipt.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.


## v5.7.0 - 2026-09-06

- Fixed new capsules being inserted at the right edge; newly created capsules now start at the left and subsequent capsules follow in order.
- Optimized attachment sending with batched materialization, in-flight byte backpressure, and immediate release of Base64, preview, and source-file references after send.
- Coalesced short-burst state writes while preserving write ordering, reducing disk writes and state-lock contention.
- Hardened packaged runtimes to exclude `.mimosa` session state and internal metadata from application payloads.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.


## v5.6.4 - 2026-09-05

- Restored live streaming of reasoning summaries and reply text on the phone after a desktop GPT app update broke the old preview pipeline; streaming now reads the official desktop app-server bridge token-by-token.
- Fixed a duplicated full reply briefly flashing after streaming finished; the streamed reply is now finalized in place without re-rendering.
- The official bridge now rebuilds itself automatically after a timeout instead of failing the send.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.

## v5.6.3 - 2026-09-04

- Fixed the phone task list not following the desktop GPT sidebar when the phone connects to the computer over the LAN peer-to-peer transport.
- Fixed Windows process detection missing ChatGPT/Codex clients installed at non-default locations or renamed builds, which made GPT Mini fail to take over and mobile sends fail with CDP control errors.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.

## v5.6.2 - 2026-09-01

- Added a Max lifetime (永久) Pro membership tier with a `$16 ≈ ¥114` in-app purchase entry and activation via iDataRiver authorization code.
- Wired the iDataRiver in-app purchase URLs for Pro monthly/quarterly/annual and Max lifetime, and refined the plan button typography and vertical alignment so the title and price are centered.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.

## v5.6.1 - 2026-08-28

- Fixed Windows reasoning summaries and tool-call progress not appearing after a reply.
- Fixed Windows user messages disappearing after refreshing the webpage or reopening the app.
- Temporarily hid the WeChat payment method 2 entry on both macOS and Windows while retaining the implementation for later restoration.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.


## v5.6.0 - 2026-08-27

- Added official queue-based follow-up sending: messages sent while a task is running now line up in GPT's native queue and stay visible on the desktop app.
- Switched thread switching and thread deep links to the official thread routing path and retired simulated menu clicks.
- Migrated model, reasoning effort, archive, rename, compact, speed mode, and permission mode controls to direct official API calls for more reliable results.
- Stopping an active reply now uses the official interrupt channel first, with an automatic fallback.
- Fixed Windows not responding to thread deep links opened from notifications or external apps by adding a dedicated Windows-specific routing path.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.



## v5.5.5 - 2026-08-20

- Improved attachment preview stability across thread refreshes and task switching.
- Fixed thread action labels and made the latest conversation section expand/collapse reliably.
- Fixed false “instruction received” and CDP-failure reports during normal thread read acknowledgements.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.

## v5.5.4 - 2026-08-14

- Added official DeepSeek wallet-balance rings with configurable amount ceilings and OpenCode Go 5-hour, weekly, and monthly quota rings that appear only for the detected provider.
- Remembered the selected DeepSeek balance ring, display state, and amount ceiling while refreshing provider usage every 30 seconds.
- Removed individual text, attachment, image, and video limits while retaining the membership plan's total monthly traffic quota.
- Stopped webpage refresh and background synchronization from repeatedly taking ownership of the task currently selected on the desktop.
- Fixed repeated DeepSeek balance-ring rendering that could freeze the mobile interface after a few swipes.
- Fixed newly created tasks being reclaimed by the previous task, switching away automatically, or receiving the first message in the wrong task.
- Improved cross-task send confirmation and terminal-state classification so failed or incomplete work is not reported as successfully completed.
- Fixed completed-task unread dots remaining visible after the task was opened.
- Published refreshed Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.


## v5.5.3 - 2026-08-11

- Made server membership records authoritative when restoring and displaying entitlements on macOS and Windows.
- Unified task-list and conversation refresh behavior for page open, foreground resume, notifications, and task-state changes.
- Adjusted the top status-capsule safe area for the latest system blur treatment.
- Fixed first-message routing after creating normal and project tasks so messages stay in the new task.
- Fixed completed-task unread dots not appearing or not clearing after the task was viewed.
- Fixed failed tasks occasionally being reported as completed.
- Fixed rename, archive, approval-card, and archive-confirmation actions against the latest GPT interface.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.

## v5.5.2 - 2026-08-08

- Added forced task-list and conversation refresh after opening a task from a message notification.
- Restored fast-mode state reading and switching after the 5.5.1 frontend regression.
- Restored clipboard image paste into the attachment queue while preserving accompanying text.
- Improved queued-message detection and live synchronization for the updated GPT / Codex interface.
- Extended hour-and-minute duration formatting to running, completed, failed, and stopped tasks.
- Added atomic membership-state writes and local backup recovery to reduce entitlement loss during upgrades.
- Fixed Windows controlled-GPT relaunch after the GPT client had been closed.
- Fixed Windows Max membership upgrade recovery and several control-panel clipping issues.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.

## v5.5.1 - 2026-08-06

- Reissued the fully validated macOS, Windows, and Android release under the correct GPT Mini v5.5.1 formal version.

- Added an animated right-side quick-action control with configurable visibility and spacing that adapts to the number of actions.
- Added independent collapse controls for pinned, project, SSH, and conversation task sections while keeping SSH tasks visible when projects are collapsed.
- Added web and discounted WeChat payment choices, Pro pricing, Max lifetime membership guidance, and per-device notification controls.
- Unified the macOS and Windows control-panel layout, typography, icons, status capsules, connection flow, and membership presentation without changing platform-specific startup behavior.
- Improved plan progress capsules, queued-message stacking, long-running duration formatting, image previews, and DeepSeek V4/V4-Pro model labels.
- Improved project task creation so project, branch, and Worktree choices remain aligned and the new task stays selected.
- Fixed brief replay of the previous completed reply after sending a new instruction, temporary mobile image expiry, and SSH sections disappearing after project collapse.
- Removed custom clipboard polling that interfered with native paste/read menus on iPhone, iPad, and Safari.
- Fixed Windows membership expansion, text overlap, payment alignment, and related control-panel spacing issues.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.

## v5.5.0 - 2026-08-06

- Added an animated right-side quick-action control with configurable visibility and spacing that adapts to the number of actions.
- Added independent collapse controls for pinned, project, SSH, and conversation task sections while keeping SSH tasks visible when projects are collapsed.
- Added web and discounted WeChat payment choices, Pro pricing, Max lifetime membership guidance, and per-device notification controls.
- Unified the macOS and Windows control-panel layout, typography, icons, status capsules, connection flow, and membership presentation without changing platform-specific startup behavior.
- Improved plan progress capsules, queued-message stacking, long-running duration formatting, image previews, and DeepSeek V4/V4-Pro model labels.
- Improved project task creation so project, branch, and Worktree choices remain aligned and the new task stays selected.
- Fixed brief replay of the previous completed reply after sending a new instruction, temporary mobile image expiry, and SSH sections disappearing after project collapse.
- Removed custom clipboard polling that interfered with native paste/read menus on iPhone, iPad, and Safari.
- Fixed Windows membership expansion, text overlap, payment alignment, and related control-panel spacing issues.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.

## v5.4.2 - 2026-07-29

- Added desktop Safari website-notification setup for saved Mac and Windows device profiles.
- Improved notification-click routing so same-device tasks open directly while cross-device tasks ask before switching through the existing device switcher.
- Replaced the full-screen cross-device prompt with a compact Liquid Glass notice below the top capsule.
- Increased the seven-day trial traffic allowance to 7 GiB.
- Added clear Max lifetime membership purchase and two-group QQ support guidance to the macOS and Windows control panels.
- Fixed Windows non-interactive SYSTEM launches from taking ownership of the signed-in user's GPT Mini state or backend.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.

## v5.4.1 - 2026-07-26

- Improved Windows control-panel startup responsiveness by rendering the first screen before serial low-priority service and status work begins.
- Improved controlled GPT readiness checks with bounded TCP/CDP phases, cached Node discovery, and cooldown protection against repeated relaunches.
- Reduced repeated listener enumeration and synchronous status work that could make the Windows panel feel stuck while opening.
- Published the Windows x64 installer only; macOS remains on v5.4.0 and Android remains on v2.0.3.

## v5.4.0 - 2026-07-26

- Added goal and plan modes to the mobile interface, including native goal actions and full-screen Markdown plan review, adjustment, execution, and skip controls.
- Added complete touch scrolling for long plans while keeping the action area and adjustment input accessible.
- Improved the add menu with composer-matched Liquid Glass styling, full-row hit targets, outside dismissal, lower opening cost, and more stable mobile keyboard focus.
- Improved context usage reporting to follow the latest real GPT/Codex value after compaction instead of retaining a locally inferred older value.
- Improved entitlement resilience so transient network or service failures retain a locally valid membership and retry automatically.
- Fixed Windows control panels reusing an incompatible older backend, which could break Pro status, phone connectivity, notifications, new-task options, attachments, and version reporting together.
- Fixed web-push subscription failures, misleading new-task read errors, attachments downloading as file.json, missing icon/math assets, and incorrect local attachment routing.
- Fixed plan-card overlap, blocked touch scrolling, and add-menu areas that could not be tapped.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.

## v5.3.6 - 2026-07-22

- Added automatic Worktree creation when selecting a non-main branch before creating a task on macOS and Windows.
- Added Mermaid flowchart rendering with dark-theme colors, full-screen viewing, and horizontal navigation.
- Added a unified pinned area for pinned tasks and pinned projects, plus an optional top fade-glass appearance setting.
- Improved task selection, project grouping, pin state, and ordering to follow the official GPT desktop task list more closely.
- Improved foreground resume and completed-result display while moving full-history reconciliation to the background.
- Fixed SSH groups disappearing after refresh, pinned items falling to the bottom, and completed replies replaying briefly after reopening a task.
- Fixed Windows update verification on PowerShell environments without `Get-FileHash` by using the built-in .NET SHA-256 implementation while retaining mandatory size and digest checks.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.

## v5.3.5 - 2026-07-20

- Added Windows system-tray residency so minimizing or closing the control panel keeps GPT Mini available and the window can be restored from the tray.
- Improved project and task synchronization with the latest GPT sidebar identifiers, deletion state, pinned order, and provisional-to-final task identity changes on macOS and Windows.
- Improved SSH project and task ordering to follow the GPT sidebar before falling back to update time.
- Improved model, reasoning-level, and permission handling before the first message in a newly created blank task.
- Fixed newly created tasks jumping back to the previously selected task during list refresh.
- Fixed successful task creation being reported as failed when GPT had already entered the new blank task.
- Fixed branch detection for Git repositories that do not yet have an initial commit.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.3 universal WebView download assets.

## v5.3.4 - 2026-07-19

- Added new-task creation inside the currently selected SSH remote project on macOS and Windows.
- Improved entitlement-state synchronization and secure relay validation across both desktop platforms.
- Reworked completion and live-progress notification scanning to process only appended conversation data.
- Fixed notification scanning saturating the local backend when many recent or long conversations were present.
- Fixed model switching from sending a global Escape action that could interrupt a running task.
- Published matching Apple Silicon, Intel, Windows x64, and Android v2.0.2 universal WebView download assets.

## v5.3.3 - 2026-07-17

- Enabled the first public Windows one-click update target for users already running GPT Mini 5.3.2 or later.
- Improved new-task defaults to use local execution, the project's main/default branch, and no extra Worktree by default.
- Improved project task creation against the latest GPT sidebar project identifiers and branch-loading behavior.
- Improved desktop-upgrade prompts and settings typography hierarchy across the shared mobile interface.
- Fixed newly created tasks being replaced by the previously selected task during list refresh.
- Fixed project task creation failures being reported as a generic CDP port problem instead of the actual failing stage.
- Fixed highest and ultra reasoning badges temporarily using the medium-state color before live capabilities finished loading.
- Refreshed the GPT Mini v5.3.3 Android download asset to the independent repository's v2.0.0 universal WebView build.

## v5.3.2 - 2026-07-17

- Added customizable three-ring context, 5-hour quota, and weekly quota visualization.
- Added API Key and CCSwitch model-catalog discovery while preserving existing account and catalog behavior.
- Added an optional real-time progress notification setting, disabled by default.
- Improved model-specific reasoning-level discovery so the menu shows only capabilities supported by the current model.
- Improved model and reasoning menu caching, settings layout, version display, and Grok process-capsule presentation.
- Fixed API-login models appearing gray or switching to the wrong catalog entry.
- Fixed Kimi K3 and other relay models reporting a failed footer confirmation after a successful switch.
- Fixed queued-message guidance targeting after quota notices changed the composer layout.
- Fixed incomplete Grok/relay token events reducing context usage to an incorrect value near 1%.
- Fixed explicit user-stopped tasks being reported as model failures.
- Published matching Apple Silicon, Intel, Windows x64, and Android v1.25.10 ARM64 download assets for GPT Mini v5.3.2.

## v5.3.1 - 2026-07-16

- Added automatic controlled-mode handoff when GPT Mini is already running and the user opens the official GPT client, while preserving confirmation for an existing working session.
- Added the latest Android v1.25.6 ARM64 package from the independent Android release repository.
- Improved task-plan expansion, progress animation, high-refresh rendering, and completed-task history restoration.
- Improved automatic retry and recovery for initial configuration and encrypted LAN connection negotiation.
- Improved Mac controlled-mode handoff latency and Windows controlled-client status tolerance.
- Fixed normal-chat task creation, cross-project selection, and accidental project inheritance.
- Fixed branched tasks created as a new task or Worktree not appearing in the mobile task list.
- Fixed reasoning-strength badges showing state from another task after switching tasks.
- Published matching Apple Silicon, Intel, Windows x64, and Android download assets for GPT Mini v5.3.1.

## v5.3.0 - 2026-07-16

- Upgraded the public remote-access entry from HTTP to HTTPS on macOS and Windows. Users should rescan or recopy the full URL; existing iOS Home Screen Web Apps should be re-added from the HTTPS URL.
- Added project, runtime location, Git branch, and isolated Worktree choices when creating a task, plus Worktree markers in the task list.
- Added automatic encrypted LAN DataChannel routing with public-relay fallback and improved multi-device primary-device deduplication.
- Updated model labels to match the current official catalog and exposed the highest reasoning level only when the account actually supports it.
- Added Windows in-app update checks and one-click installation for future releases.
- Improved Liquid Glass cards, task-plan progress, queued-message presentation, iOS keyboard layout, task-state caching, and background polling efficiency.
- Changed completion notifications so background tasks no longer replace the task currently being viewed; navigation happens only after the user clicks the notification.
- Fixed iOS Home Screen Web App credential recovery, collapsed pinned/project task selection, minimized-window sending, missing projects, stale gray model badges, and duplicate Mac device entries.
- Published matching Apple Silicon, Intel, Windows x64, and Android download assets for GPT Mini v5.3.0.

## v5.2.2 - 2026-07-14

- Added incremental live rendering for GPT reasoning and final replies, with smoother handoff to completed task history.
- Added native task-plan cards with expandable steps, progress, and code-change summaries.
- Added iOS Bark notifications for Pro and Max users when tasks complete or stop with an error.
- Added Max multi-device connections with a fixed primary device, per-device colors, and quick switching.
- Improved model, reasoning, and standard/fast mode controls for newly created tasks.
- Improved model ordering, full/short model-name display, fast-mode status, and responsive control sizing.
- Improved cached task switching, iPad sidebar behavior, long task titles, pinned styling, and streaming Markdown rendering.
- Fixed repeated reasoning or reply content during live output and after task completion.
- Fixed Max entitlement state being lost during startup or after switching to a secondary device.
- Fixed internal process labels, bold stage markers, and non-reply content leaking into the main conversation.
- Published matching Apple Silicon, Intel, Windows, and Android download assets for GPT Mini v5.2.2.

## v5.2.1 - 2026-07-12

- Added online verification for bare domains so only real reachable websites become clickable links.
- Changed the context compression action to use GPT's native compact command instead of sending plain text.
- Improved localized failure details for quota, sign-in, network, connection-reset, and service errors.
- Improved automatic standard/fast mode refresh without opening the model or reasoning menu.
- Fixed newly created tasks becoming temporarily unselectable when the desktop client used a provisional task ID.
- Fixed internal reasoning-stage headings appearing as large bold reply text instead of compact process capsules.
- Fixed repeated normal-task creation on Windows after completing a reply.
- Fixed intermittent local relay connection resets during message sending and status refresh.
- Improved Mac guardian behavior after membership expiry, remote activation, and lid-close transitions.
- Fixed Android non-Liquid-Glass composer and light thread-menu visibility combinations.
- Published matching Apple Silicon, Intel, Windows, and Android download assets for GPT Mini v5.2.1.

## v5.2.0 - 2026-07-11

- Officially renamed the user-facing product from Codex Mini to GPT Mini while preserving existing settings, entitlement, thread, and access data during upgrades.
- Added compatibility with the merged ChatGPT/Codex desktop client on macOS and Windows, including controlled-client startup and current model/reasoning state detection.
- Introduced the Liquid Glass interface across thread navigation, status controls, composer, menus, and responsive mobile/tablet layouts.
- Added three-ring context and account-quota visualization, expanded model/reasoning controls, standard/fast mode switching, and per-status display customization.
- Improved cached thread switching, background refresh after returning to the page, 40-message history paging, and on-demand rendering of detailed process steps.
- Improved tool-process capsules with localized, natural-language labels while filtering internal stage markers and parser noise from replies.
- Expanded attachment and generated-image preview/download support, queue controls, clickable URLs, long thread titles, and mobile scrolling behavior.
- Fixed model selection briefly reverting to the previous model, duplicate pasted images, broken queue deletion, missing failure details, and stale thread content.
- Published matching Apple Silicon, Intel, Windows, and Android download assets for GPT Mini v5.2.0.

## v4.5.2 - 2026-06-30

- Published Apple Silicon, Intel, Windows, and Android download assets for Codex Mini v4.5.2.
- Added project thread expand/collapse behavior so large project lists stay compact.
- Improved mobile settings organization, entry icons, status-display ordering, and status indicator animation.
- Fixed internal process summaries and handoff notes appearing in mobile replies.
- Fixed attachment cards being inserted into the middle of replies or misdetected from Markdown text.
- Fixed the Mac guardian screen so changing thread-card visibility refreshes immediately.

## v4.4.2 - 2026-06-20

- Published Apple Silicon, Intel, and Windows installers for Codex Mini v4.4.2.
- Added older-thread loading for the mobile thread list.
- Fixed SSH remote threads being hidden by local thread pagination.
- Published a cleaner Windows installer payload with runtime files only, excluding internal docs, packaging scripts, and build source.

## Unreleased

- Converted this branch into a local-only open-source edition.
- Removed hosted access, payment, activation, and test-build distribution code paths.
- Kept the core local phone-to-Codex bridge, thread list, send, status, model menu, and macOS wrapper app.
