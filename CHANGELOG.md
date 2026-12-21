# 更新记录（CHANGELOG）

> 本仓库记录洛琪希 AI 桌宠 · **桌面应用版** 的公开发行版本。版本号规则：发行版 `2.5.0-release.1` / 桌面端 `2.5.0-desktop.1`。

---

## v2.5.0 · 2026-12-20（2026-12-21 修复并重打）

### 12-21 更新（修复与 DeepRelay 中转站联动）

- **触控失灵根治**：`src/main.js` 的 100ms `syncInteractiveAtCursor()` 对 `screen.getCursorScreenPoint()`（Electron 45 在 Windows 已返回 DIP）又调用了一次 `screenToDipPoint()`，在 125% 等缩放下命中区域缩成约 0.8 倍并被轮询误切穿透；去掉二次换算后点击与悬停恢复正常。
- **面板模式：打开面板不再挡住浏览器**：检测到 `.overlay:not(.hidden)` 打开时 `setPanelMode(true)` 临时 `setAlwaysOnTop(false)` + `setSkipTaskbar(false)`；面板期间只有 `.panel` 卡片矩形内接管鼠标、卡片外穿透；桌面版 CSS 去掉 overlay 遮罩背景 / 模糊；新增提示条 `#roxy-panel-tip`「面板已临时取消置顶 · 点卡片外可直接操作浏览器/桌面 · 点任务栏图标回到面板」；打开面板时 `win.show()` + `win.focus()`；配置面板新增「复制授权码」按钮 `#roxy-copy-code`；关闭后按用户显示层级 / 任务栏设置恢复。
- **配置界面重做（紫调液态玻璃）**：面板改为 860px 居中悬浮玻璃卡（主色 `#7C6CFF` / `#B6A9FF`，毛玻璃 blur 18–30px、高光描边、紫色渐变主按钮）；结构改为「1 · AI 大脑」在上、「2 · 声音与语音」在下；AI 卡先选「🌐 在线 API」/「🔗 DeepRelay 中转站」（调试完整版另有本地模型）；DeepRelay 模式不显示手填接口地址 / 模型，直接嵌入账号与桌宠专用 Key、模型档位、700K 上下文与自动压缩、用量 / 费用、低余额提醒、TTS 说明；新增 `web/css/config-glass.css`、`web/js/config-glass.js`。
- **修复设备码授权码框不显示**：`renderLogin()` 只设 `box.style.display='block'` 没有移除 `class="hidden"`（`.hidden{display:none!important}` 永久隐藏 `#drp-device-box`），改为 `box.classList.toggle('hidden', !show)`；真实走通「填站点 → 设备码登录 → 6 位授权码 → 授权成功 → 面板显示已授权 / 余额 / 专用 Key」。
- **修复托盘 / 右键「AI 设置」打不开**：`page-adapter.js` 的 `openPanel('ai' | 'voice' | 'config')` 映射到 `btn-config`；`roxy-release.js` 的 release-chip 与欢迎卡同样回落 `btn-config`；高配档位动态适配（无 pro 时用 `deepseek-v4.1-flash-1214`）；流式 / 手机版缺费用响应头时从 `/api/pet/logs` 补记本次 / 会话费用与请求次数；`deeprelay-pet.js` 的 `wrapVoiceBridge()` 对冻结的 `RoxyReleaseBridge.voiceTts` 做 `Object.isExtensible` 兜底。
- **DeepRelay 中转站联动（测试版 · 暂不上架、不公开注册）**：配置探测 / 快捷填入 / 模型拉取 + 设备码登录与本机回调登录、自动创建或选择桌宠专用 Key、一键填入 AI 接口；余额 / 低余额阈值 / 每日预算；请求自动带 `X-Relay-Channel: pet` 与 `X-Relay-Profile`；省钱 / 标准 / 高配三档；700K tokens 上限、约 80% 自动压缩摘要、50% / 75% / 90% 提示、手动「立即整理记忆」；LLM 与 TTS 费用分开统计，本地 GPT-SoVITS / 系统 TTS 不消耗中转站额度；402 / 403 / 429 / 5xx 角色化报错。内测名额 10 位、每位 ¥3 免费额度。
- **同步手机版**：工具栏新增「🔗 中转站」入口（独立 DeepRelay 联动弹窗，紫调液态玻璃），手机版版本提升为 `2.5.0-mobile.1`，在独立仓库 `roxy-mobile-demo` 发布。

### 亮点（12-20 初版）

- **「⚙ 配置」统一配置页**：原来独立的「🤖 AI」与「🔊 声音」面板合并为 `#panel-config` 单页（上半段「🔊 声音」、下半段「🤖 AI 大脑」），工具栏只保留一个 `⚙ 配置` 按钮；`openPanel` 把 `ai` / `voice` / `config` 统一映射到配置页，右键菜单与托盘的「AI 设置」「声音设置」入口也打开同一页。
- **「更多」页签精简为 5 个**：控制中心（`✨ 更多`）移除与配置页重复的「记忆人格」「语音路由」页签，保留 🎨 视觉动效 / 💛 陪伴专注 / 🛠️ 服务权限 / 📦 数据调试 / 📜 协议与声明。
- **局域网 AI 免 Key 识别**：`onlineReady` 现在把 `127.0.0.1` / `localhost` / `[::1]` / `10.x.x.x` / `192.168.x.x` / `172.16–31.x.x` / `*.local` 都视作本地接口，API Key 可留空；修复了局域网另一台机器的 Ollama 或 Android 模拟器（`10.0.2.2`）被误判成「未配置」的问题。
- **新版重新打包**：2.4.1 的 exe 内嵌的仍是旧网页；2.5.0 用 electron-builder 26.18.0 + Electron 45.7.0 离线重打安装版 / 免安装版，新包已包含统一配置页、精简页签与局域网免 Key 识别。
- **版本统一到 2.5.0**：`package.json` 2.5.0 / 安全桥 `2.5.0-desktop.1` / 界面与前端 `2.5.0-release.1` / 协议版本 `2026-12-18.4`。

### 校验信息

| 附件 | 大小 | SHA-256 |
| --- | --- | --- |
| `RoxyDesktopPet-2.5.0-Setup-x64.exe`（安装版） | 167,244,643 B（约 159.5 MB） | `fbefc6c4f8b517811746685ad7770c9ffdab05dc49ad2e726ea6484e02c6d1f6` |
| `RoxyDesktopPet-2.5.0-Portable-x64.exe`（免安装版） | 150,569,482 B（约 143.6 MB） | `ce5316cda2c887617a73743b3212d849922154b3a38e5bbe6d6971ed0548187d` |

> 2.5.0（12-20 初版）由打包后的 `dist/win-unpacked` 自检通过；**12-21 修复触控失灵、面板置顶、配置界面紫调液态玻璃与设备码授权码框后已重新打包**，以上校验值为 12-21 最终包（安装版 LastWrite 2026-12-21 14:00，免安装版 14:03）。安装包未签名（无代码签名证书，首次运行可能有 SmartScreen 提示）。上一版 2.4.1 仍保留在 Releases 历史中。

---

## v2.4.1 · 2026-12-19

### 亮点

- **AI 设置文案更直白**：发行版 AI 面板去掉「本地免费模型（发行版已移除）」等说明，改为 OpenAI 兼容接口填写指引（在线 DeepSeek：`https://api.deepseek.com/v1` / `deepseek-chat` / API Key；本地 Ollama：`http://127.0.0.1:11434/v1` / `qwen3:4b` / Key 留空）；`roxy-release.js` 的 503 报错、欢迎卡片与日志文案同步改为「还没有配置 AI 接口」。
- **语音面板布局修复**：`#ext-tts-fields` 改为 `display: contents` 参与两列 `.grid` 网格，外部 TTS 4 个字段与语速 / 音量滑块对齐；无头 Edge 实测标签右边缘 653px、输入框左边缘 667px、滑块宽 396px。
- **人物点击 / 穿透优化**：命中矩形外扩 15% → 20%，`#mesh-stage` 画布兜底；光标进入角色 / 按钮立即接管鼠标，兜底轮询 280ms → 100ms，失焦后按光标位置同步。
- **显示层级**：桌面右键菜单与托盘菜单新增三档单选项 —— 全屏也能看到（`screen-saver`）/ 无边框窗口也能看到（`floating`）/ 只在桌面能见到（不置顶）；`displayLayer` 写入 `settings.json`。
- **任务栏显示图标**：新增 `showInTaskbar` 开关并默认显示（`skipTaskbar: !showInTaskbar`），切换后实时生效并持久化。
- **主题四模式**：🕒 按时间（06:30–18:30 明亮）/ ☀️ 明亮 / 🌙 夜间 / 🖥️ 跟随 Windows（监听 `prefers-color-scheme` 实时切换）；控制中心视觉页与桌面右键菜单均可切换，`system/light/dark/auto` 实测生效并持久化。
- **版本统一到 2.4.1**：发行版 `2.4.1-release.1` / 桌面端 `2.4.1-desktop.1` / 协议版本 `2026-12-18.4`。完整包含 2.4.0 的全部内容。

### 校验信息

| 附件 | 大小 | SHA-256 |
| --- | --- | --- |
| `RoxyDesktopPet-2.4.1-Setup-x64.exe`（安装版） | 167,171,837 B（约 159.4 MB） | `a6cd7ebecdcb75925e1570b856b33274da205add9c330b64d11833513b90e6ce` |
| `RoxyDesktopPet-2.4.1-Portable-x64.exe`（免安装版） | 150,515,405 B（约 143.6 MB） | `8b3d3c9e7bdc727692b1d220c1550047b513b8805d6e7084b9a70488bd07ec83` |

> 2.4.1 基于 2.4.0 修正包（已补回 4 个视觉脚本）构建：安装版解压检查目录 950 个文件（450.72 MB），`resources/web` 与发行版 `web/` 100 个文件逐一 SHA-256 一致（missing=0 diff=0）；`RoxyCamera` / `RoxyRecognize` / `RoxyVision` 与 30 条动作库完整；Electron 真实冒烟 `Runtime.exceptionThrown = 0`、无控制台错误。上一版 2.4.0 仍保留在 Releases 历史中。

---

## v2.4.0 · 2026-12-19

### 亮点

- **桌面端去掉加载界面**：本地资源直接呈现，不再显示网页版的 `#bootscreen`；模型在后台静默加载。
- **修复重启后配置丢失（严重问题）**：桌面静态服务首次随机选取端口后固定复用（写入用户数据 `settings.json.webPort`），浏览器 `localStorage` 不再因 origin 端口变化而清空——协议同意、AI 配置、记忆、Agent 设置重启后全部保留。
- **IPC 安全加固**：主窗口校验 + 当前静态服务 URL 校验，仅信任主窗口与本地静态服务。
- **版本统一到 2.4.0**：发行版 `2.4.0-release.1` / 桌面端 `2.4.0-desktop.1` / 协议版本 `2026-12-18.4`。
- **网页资源精简**：删除未被引用的模型备份与文档（`models/roxy_studio`、`models/roxy_live2d/_backup`、`models/roxy_live2d/Roxy_V1.2048` 等），前端资源体积进一步减小。
- **打包修正**：补回 4 个在精简时被遗漏的前端脚本（`roxy-camera.js`、`roxy-recognize.js`、`roxy-vision.js`、`roxy-motions.js`）——摄像头校准测试 / 摄像头心情识别 / 智能识别（视觉）/ 表情动作模块随包完整生效。
- **发布前全量实测**：安装 / 卸载（全部文件逐一 SHA-256 比对一致、快捷方式清理）、同用户目录重启持久化、免安装版启动、Edge 在线语音（合成 + 本地缓存命中）、OCR、截屏、剪贴板、Agent L0、控制中心 7 页签全部通过。

### 包含内容

- 首启协议门（四篇法律文档滚动解锁 + 三项勾选）与「接线引导」（AI 大脑 / 声音 / Agent 助手）
- 洛琪希形象与表现：自研 RuiC-2D 网格模型（默认）/ Live2D 经典备用、16 种表情、动作表情优先级队列、跟随系统明暗主题与光影、深夜困倦（自动哈欠 / 眯眼）、毛玻璃气泡与头顶输入舱
- AI：直连任意 OpenAI 兼容接口（本地自建 Ollama / llama.cpp / LM Studio / vLLM 或在线 API），角色设定（系统提示词）、记忆轮数、回复长度上限
- 语音：内置轻量 Edge 在线语音（5 音色 + 本地缓存）/ 浏览器内置语音 / 外部 OpenAI 兼容 TTS（`/audio/speech`）；语速、音量、回复语言（跟随 / 中文 / 日语附译文）；语音路由
- 记忆与陪伴：记忆分层、长期事实、摘要归档、加密导出；番茄钟 / 学习陪伴、心情打卡、虚拟投喂、文字小游戏、心情卡片、主动陪伴、成就
- Agent 助手：L0 规则（离线 0 token）+ L1 / L2 模型规划（复用所配置 AI 接口）；8 个白名单工具（`open_app` / `analyze_screen` / `search_files` / `get_system_info` / `get_time` / `clipboard_read` / `clipboard_write` / `media_control`）；执行前确认（300 秒单次令牌）；识图 OCR（Tesseract.js 本地）
- 摄像头与识图：本地 MediaPipe（人脸 / 衣物分割）+ face-api + 色板 / 光线算法；5 步校准；隐私开关；画面不上传
- 控制中心 7 页签：🎨 视觉动效 / 💛 陪伴专注 / 🧠 记忆人格 / 🎤 语音路由 / 🛠️ 服务权限 / 📦 数据调试 / 📜 协议与声明
- 桌面宿主：Electron 45.7.0，透明窗口、点击穿透、四边硬边界、托盘与右键菜单、老板键 `Ctrl+Alt+H`、紧急停止 `Ctrl+Alt+Shift+X`，退出时同时关闭便携语音子进程、无后台残留

### 校验信息

| 附件 | 大小 | SHA-256 |
| --- | --- | --- |
| `RoxyDesktopPet-2.4.0-Setup-x64.exe`（安装版） | 167,169,132 B（约 159.4 MB） | `5d0c67ca3e486dc256a93d5ef9368f2e298f91bf14825c0cb83bfe95bc2cfc2a` |
| `RoxyDesktopPet-2.4.0-Portable-x64.exe`（免安装版） | 150,564,424 B（约 143.6 MB） | `969e0e8577d12fc7f897ebed0258d58fb4ec498a4f97c36d1cd80dac8c1fc8e0` |

> 2026-12-19 修正打包说明：2.4.0 首次打包时「精简 web」误删了 4 个仍被 `index.html` 引用的前端脚本（`roxy-camera.js` / `roxy-recognize.js` / `roxy-vision.js` / `roxy-motions.js`），会导致摄像头校准、摄像头心情识别、智能识别（视觉）与表情动作库静默失效。已在修正包中补回并重建 `release-meta.json`、重新打包；修正包实测模块加载正常（`RoxyCamera` / `RoxyRecognize` / `RoxyVision` 均为 object，`ROXY_DECK_MOTIONS` 30 条），安装 / 卸载（952 文件逐一 SHA-256 一致）与重启持久化验证通过，0 运行时异常。请以本页 / Releases 给出的哈希为准。

---

## v2.3.4 系列（演进摘要）

- 新增四篇法律文档与首启协议门（滚动阅读解锁 + 三项勾选 + 版本变化重弹 + 控制中心可回看 / 重新引导 / 撤销同意）。
- 新增「接线引导」：AI 大脑分为「本地自建」（Ollama / llama.cpp / LM Studio / 其他本地）与「在线 API」（DeepSeek / OpenAI / 硅基流动 / 自定义在线）两组；声音三选一；Agent 助手 4 种规划方式卡片 + 执行前确认开关。
- Agent 面板增强：`⚙️ Agent 设置与本地模型搭配`（确认开关持久化）；任务面板、已注册工具、最近任务记录。
- 发行版移除全部本机后台服务（旧调试版的 8000 / 8090 / 8091 / 8092 / 8098），改为客户端本地能力 + 用户自备 OpenAI 兼容接口。
- 法律文档与协议版本迭代到 `2026-12-18.4`（精简免责声明、明确虚构角色与未成年人监护条款、补充本地自建与 Agent 说明）。

---

## v2.3.0 → v2.3.3（背景）

- 网页前端重构并补齐统一功能层；控制中心 7 页签（视觉动效 / 陪伴专注 / 记忆人格 / 语音路由 / 服务权限 / 数据调试 / 协议与声明）。
- 桌面版：内置轻量 Edge 语音（便携 Python 运行时）、本机安全桥（截屏 / 打开程序 / 文件搜索 / 剪贴板 / 媒体键 / 网络代理）。
- Agent 三层框架（L0 规则 → L1 模型规划 → L2 云端规划）与 8 个白名单工具、确认令牌机制。
- 气泡不遮挡控制面板，统一毛玻璃输入舱；已校准、已记忆、已陪伴等体验功能持续迭代。