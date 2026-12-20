<div align="center">

# 洛琪希 AI 桌宠 · 桌面应用版

**住在 Windows 桌面上的洛琪希（Roxy Migurdia）** —— 会动、会说话、会聊天、能陪你专注的本地桌面宠物。

发行版 `2.5.0-release.1` ｜ 桌面端 `2.5.0-desktop.1` ｜ 协议版本 `2026-12-18.4` ｜ Electron 45.7.0

[**⬇️ 下载 Releases**](https://github.com/LIHAO418/roxy-desktop-pet/releases/tag/v2.5.0) · [功能总览](docs/01-功能介绍.md) · [快速开始](docs/02-快速开始.md) · [配置教程](#-配置教程ai--tts--agent--摄像头) · [常见问题](docs/07-常见问题-FAQ.md)

</div>

![洛琪希 AI 桌宠 2.5.0 桌面应用版](https://cdn.jsdelivr.net/gh/LIHAO418/roxy-desktop-pet@main/docs/images/v250-cover.jpg)

> **干净出厂，不含任何模型。** 桌面应用版不内置 AI 大模型与语音模型，也不包含、不启动、不探测任何本机后台服务（旧版调试环境的 8000 / 8090 / 8091 / 8092 / 8098 全部已移除）。
> AI 与语音由你按文末的 [配置教程](#-配置教程ai--tts--agent--摄像头) 自己接入：本地自建（Ollama / llama.cpp / LM Studio 等）可以全程离线，也可以使用自备的在线 API。
>
> **免费、非商业、同人作品**，仅供学习与体验。首次启动需完整阅读并同意 [四篇法律文档](legal/) 后才能进入。

---

## 📦 下载

前往 **[Releases · v2.5.0](https://github.com/LIHAO418/roxy-desktop-pet/releases/tag/v2.5.0)** 下载（本仓库 Releases 只提供桌面应用版的两个安装包；因 GitHub 附件名会过滤中文字符，附件采用英文名，对应关系见下表）：

| 附件 | 大小 | 说明 |
| --- | --- | --- |
| `RoxyDesktopPet-2.5.0-Setup-x64.exe`（安装版） | 159.3 MB | NSIS 安装器：可改安装目录，自动创建桌面 / 开始菜单快捷方式；安装后约 451 MB |
| `RoxyDesktopPet-2.5.0-Portable-x64.exe`（免安装版） | 143.5 MB | 单文件绿色版，双击即用（首次启动自解压约 18–20 秒） |

**SHA-256 校验值**

| 安装包 | 字节数 | SHA-256 |
| --- | --- | --- |
| `RoxyDesktopPet-2.5.0-Setup-x64.exe`（安装版） | 167,089,145 | `b806bfdf80cc560736ad7e636c92c771d7c2d0f50546858147c2150362d42986` |
| `RoxyDesktopPet-2.5.0-Portable-x64.exe`（免安装版） | 150,466,815 | `a74238ea47ce9ea57281da424b412c1276597f03e130e4c5405cf87d1badf058` |

- **系统要求**：Windows 10 / 11 x64。无需安装 Python、Node.js 或任何运行库；桌面版自带便携语音运行时（约 29.5 MB）。
- **未签名提示**：安装包没有代码签名证书，首次运行可能被 Windows SmartScreen 拦截，请点「更多信息 → 仍要运行」。
- **本仓库只发布桌面应用版**：网页版因服务器原因不单独上架；安装包已包含全部客户端功能。手机版（Android Demo）在独立仓库 [LIHAO418/roxy-mobile-demo](https://github.com/LIHAO418/roxy-mobile-demo) 发布，与桌面版分开维护、互不混发。

---

## ✨ 它是什么

洛琪希 AI 桌宠是一个**本地运行的桌面陪伴与效率小工具**：透明的桌面窗口里住着洛琪希，她跟着对话和情绪换表情、做动作、开口说话，能记住你的偏好、陪你番茄钟、看你摄像头识别状态，还能通过 Agent 助手打开程序、识图 OCR、搜索文件。

- **只有「壳」和「玩法」在包里** —— AI 与语音的「电」和「网」由你自己接，不绑任何官方账号，不做任何数据回传。
- **AI**：任意 OpenAI 兼容接口（本地自建或在线 API），对话、记忆、情绪、表达全走你自己的接口。
- **语音 TTS**：桌面版内置轻量 Edge 在线语音开箱即用；也可换浏览器语音，或任何 OpenAI 兼容 `/audio/speech` 的本地 / 外部 TTS。
- **Agent 助手**：L0 规则离线秒回 + L1/L2 模型规划（用你配置的 AI 接口）+ 8 个白名单工具，模型规划的执行前先确认。
- **摄像头与识图**：MediaPipe 人脸 / 衣物分割、face-api 表情、Tesseract.js OCR，全部在浏览器本地推理，画面不上传。

### 界面一瞥

> 以下截图为按发行版 **2.5.0** 的界面与文案制作的**虚拟演示界面**（自制演示页面，不含任何个人电脑内容；实际画面可能因系统、分辨率与配置略有差异）。

| 明亮主题 | 深色主题 |
| --- | --- |
| ![明亮主题](https://cdn.jsdelivr.net/gh/LIHAO418/roxy-desktop-pet@main/docs/images/v250-theme-light.jpg) | ![深色主题](https://cdn.jsdelivr.net/gh/LIHAO418/roxy-desktop-pet@main/docs/images/v250-theme-dark.jpg) |
| 深夜困倦 · 深夜小声 | 表情与动作（16 种情绪表情 · 30 条动作） |
| ![深夜模式](https://cdn.jsdelivr.net/gh/LIHAO418/roxy-desktop-pet@main/docs/images/v250-night.jpg) | ![表情与动作](https://cdn.jsdelivr.net/gh/LIHAO418/roxy-desktop-pet@main/docs/images/v250-expressions.jpg) |
| 洛琪希主题右键菜单（显示层级 / 四主题 / 任务栏） | Agent 助手（L0/L1/L2 · 8 个白名单工具） |
| ![右键菜单](https://cdn.jsdelivr.net/gh/LIHAO418/roxy-desktop-pet@main/docs/images/v250-menu.jpg) | ![Agent 助手](https://cdn.jsdelivr.net/gh/LIHAO418/roxy-desktop-pet@main/docs/images/v250-agent.jpg) |
| ⚙ 配置 · AI 与语音同页（2.5.0 新） | 控制中心 · 视觉动效（5 页签 · 主题四模式） |
| ![统一配置页](https://cdn.jsdelivr.net/gh/LIHAO418/roxy-desktop-pet@main/docs/images/v250-config.jpg) | ![控制中心-视觉动效](https://cdn.jsdelivr.net/gh/LIHAO418/roxy-desktop-pet@main/docs/images/v250-panel-visual.jpg) |
| 控制中心 · 陪伴专注 | 控制中心 · 数据调试 |
| ![控制中心-陪伴专注](https://cdn.jsdelivr.net/gh/LIHAO418/roxy-desktop-pet@main/docs/images/v250-panel-companion.jpg) | ![控制中心-数据调试](https://cdn.jsdelivr.net/gh/LIHAO418/roxy-desktop-pet@main/docs/images/v250-panel-data.jpg) |
| 首启协议门 | 接线引导 · AI 大脑 |
| ![首启协议门](https://cdn.jsdelivr.net/gh/LIHAO418/roxy-desktop-pet@main/docs/images/v250-consent.jpg) | ![引导-AI](https://cdn.jsdelivr.net/gh/LIHAO418/roxy-desktop-pet@main/docs/images/v250-guide-ai.jpg) |
| 接线引导 · 声音 | 接线引导 · Agent 助手 |
| ![引导-声音](https://cdn.jsdelivr.net/gh/LIHAO418/roxy-desktop-pet@main/docs/images/v250-guide-voice.jpg) | ![引导-Agent](https://cdn.jsdelivr.net/gh/LIHAO418/roxy-desktop-pet@main/docs/images/v250-guide-agent.jpg) |

---

## 🆕 2.5.0 看点（桌面应用版）

- **「⚙ 配置」统一配置页**：原来分开的「🤖 AI」与「🔊 声音」合并为同一页（上半段「🔊 声音」、下半段「🤖 AI 大脑」），工具栏只保留一个 `⚙ 配置` 按钮；右键菜单 / 托盘里的「AI 设置」「声音设置」入口也打开同一页。改 AI 接口和语音不用再来回切面板。
- **「更多」页签精简为 5 个**：控制中心（`✨ 更多`）只保留 🎨 视觉动效 / 💛 陪伴专注 / 🛠️ 服务权限 / 📦 数据调试 / 📜 协议与声明，移除了与配置页重复的「记忆人格」「语音路由」页签。
- **局域网 AI 免 Key**：接口地址为 `127.0.0.1` / `localhost` / `[::1]` / `10.x.x.x` / `192.168.x.x` / `172.16–31.x.x` / `*.local` 时，API Key 可留空直接视为「已就绪」。之前只认 `127.0.0.1` / `localhost`，用局域网另一台机器上的 Ollama 或 Android 模拟器（`10.0.2.2`）会被误判成「未配置」。
- **新版重新打包，内嵌最新前端**：2.4.1 的两个 exe 内嵌的还是旧网页；2.5.0 用 electron-builder 离线重打安装版 / 免安装版，新包已包含统一配置页、精简页签与局域网免 Key 识别。
- **版本统一到 2.5.0**：发行版 `2.5.0-release.1` / 桌面端 `2.5.0-desktop.1` / 协议版本 `2026-12-18.4`；打包后 `dist/win-unpacked` 启动自检通过（协议门正常、安全桥输出 `2.5.0-desktop.1`、界面版本 `2.5.0-release.1`、配置页可同时看到声音与 AI 两段、无 console error）；打包前后 `resources/web` 58 个前端文件逐一 SHA-256 一致。
- 完整记录见 [CHANGELOG.md](CHANGELOG.md)。

---

## 🆕 2.4.1 看点（桌面应用版 · 上一版本）

- **AI 设置更直白**：AI 面板去掉「已移除本地模型」类文案，改为 OpenAI 兼容接口填写指引 —— 在线 API（如 DeepSeek：`https://api.deepseek.com/v1` + `deepseek-chat` + 你的 API Key）或本地 Ollama（`http://127.0.0.1:11434/v1` + `qwen3:4b`，Key 留空）；填完「保存」→「测试一句」即可。
- **语音设置对齐修复**：外部 TTS 的 4 个字段（地址 / API Key / 模型 / 音色）现在与语速、音量滑块一起排进同一套两列网格，不再错位。
- **点击与穿透优化**：角色命中区域外扩 20%，`#mesh-stage` 画布作为命中兜底；光标进入角色或按钮立即接管鼠标，轮询间隔缩短到 100ms，窗口失焦后按光标位置重新同步，点到角色更跟手。
- **显示层级三档可选**（右键菜单 / 托盘菜单）：全屏也能看到（最上层）/ 无边框窗口也能看到（普通置顶）/ 只在桌面能见到（不置顶）。
- **任务栏图标开关**：新增「在任务栏显示图标」，默认显示，不再只能从托盘折叠区找入口。
- **主题四种模式**（控制中心视觉页 / 右键菜单）：🕒 按时间（06:30–18:30 明亮，其余夜间）/ ☀️ 明亮 / 🌙 夜间 / 🖥️ 跟随 Windows（实时跟随系统深浅色）。
- 完整记录见 [CHANGELOG.md](CHANGELOG.md)。

---

## 🆕 2.4.0 看点（桌面应用版 · 更早版本）

- **桌面端去掉加载界面**：本地资源直接呈现，不再显示网页版的 `#bootscreen`；模型在后台静默加载。
- **修复重启后配置丢失**：桌面静态服务首次随机选取端口后固定复用，重启不再重走协议门，协议同意、AI 配置、记忆与 Agent 设置全部保留。
- **IPC 安全加固**：主窗口校验 + 当前静态服务 URL 校验，仅信任主窗口与本地静态服务。
- **版本统一到 2.4.0**：发行版 `2.4.0-release.1` / 桌面端 `2.4.0-desktop.1` / 协议版本 `2026-12-18.4`。
- **资源精简**：删除未被引用的模型备份与文档，前端从 152 个文件 / 72.5 MB 精简为 96 个文件 / 60.5 MB。
- **发布前全量实测**：安装 / 卸载（946 个文件逐一 SHA-256 比对一致）、协议门到引导全流程、Edge 语音、OCR、截屏、剪贴板、Agent L0、控制中心 7 页签全部通过，0 运行时异常。完整更新见 [CHANGELOG.md](CHANGELOG.md)。

---

## 🚀 三步开始

1. **下载并运行** 安装版或免安装版（见上方下载表）。
2. **读完协议门**：四篇法律文档滚动到底 → 逐项勾选三项声明 →「同意并继续」（不同意点「退出程序」，不写入任何数据）。
3. **接上电（接线引导）**：
   - **① AI 大脑**：选「本地自建」（Ollama / llama.cpp / LM Studio / 其他本地）或「在线 API」（DeepSeek / OpenAI / 硅基流动 / 自定义在线），填接口地址、模型名、API Key，点「测试连接」；
   - **② 声音**：默认「内置 Edge 在线语音」，可改「浏览器内置语音」或「外部 TTS 接口」；
   - **③ Agent 助手**：选默认规划方式（自动 / 仅 L0 规则 / L1 模型规划 / L2 云端规划）与「执行前先确认」；
   - 全部可跳过（「先随便逛逛」）。不配 AI 也能用形象、陪伴、本地识图与 L0 规则指令（现在几点 / 打开记事本 / 静音 / 搜文件…）。
   - 之后想改：直接点工具栏 `⚙ 配置`（AI 与声音同页），或 `控制中心 → 📜 协议与声明 → 重新引导配置 AI 与语音`。

---

## 🔧 配置教程（AI / TTS / Agent / 摄像头）

| 文档 | 你会得到 |
| --- | --- |
| [docs/01-功能介绍.md](docs/01-功能介绍.md) | 桌面应用版全部功能逐项说明（形象、气泡、统一「⚙ 配置」页、控制中心 5 页签、Agent、摄像头、陪伴、记忆…） |
| [docs/02-快速开始.md](docs/02-快速开始.md) | 安装、协议门、界面入口、日常操作与快捷键、数据存放位置 |
| [docs/03-配置指南-AI大脑.md](docs/03-配置指南-AI大脑.md) | 本地自建（Ollama / llama.cpp / LM Studio / vLLM）与在线 API（DeepSeek / OpenAI / 硅基流动…）完整步骤、字段含义、测试与排错 |
| [docs/04-配置指南-语音TTS.md](docs/04-配置指南-语音TTS.md) | 内置 Edge 语音 / 浏览器语音 / 外部 OpenAI 兼容 TTS（GPT-SoVITS、CosyVoice、openedai-speech、Kokoro-FastAPI…）配置与排错 |
| [docs/05-配置指南-Agent助手.md](docs/05-配置指南-Agent助手.md) | L0 / L1 / L2 三层规划、8 个白名单工具、确认机制、识图 OCR、任务面板用法 |
| [docs/06-配置指南-摄像头与识图.md](docs/06-配置指南-摄像头与识图.md) | 摄像头权限、5 步校准、识别模式、隐私开关与常见问题 |
| [docs/07-常见问题-FAQ.md](docs/07-常见问题-FAQ.md) | SmartScreen、连不上 AI、语音没声音、CORS、摄像头黑屏、数据在哪、怎么卸载等 |

### 一分钟看懂「你该填什么」

| 你想用的方案 | 在应用里怎么填 |
| --- | --- |
| **本地 Ollama**（最省事） | AI 接口地址 `http://127.0.0.1:11434/v1`，模型 `qwen3:4b`，Key 留空（局域网地址 `10.x` / `192.168.x` / `172.16–31.x` / `*.local` 同样免 Key） |
| **本地 llama.cpp** | 启动 `llama-server -m 模型.gguf --port 8080 --host 127.0.0.1`，接口地址 `http://127.0.0.1:8080/v1`，模型名任意 |
| **本地 LM Studio** | 启动本地服务器，接口地址 `http://127.0.0.1:1234/v1`，模型名填已加载模型 |
| **在线 DeepSeek / OpenAI / 硅基流动** | 按教程填入官方 `/v1` 地址、模型名与你自己申请的 API Key（建议单独低额度 Key） |
| **语音（默认）** | 「微软 Edge 在线语音」开箱即用（联网，文本发到微软语音服务） |
| **语音（离线兜底）** | 「浏览器内置语音」使用系统声线，完全不联网 |
| **语音（自定义 / 洛琪希原声等）** | 「外部 TTS」填任意 OpenAI 兼容 `/audio/speech` 地址（如 GPT-SoVITS 转接、CosyVoice、openedai-speech、Kokoro-FastAPI） |
| **Agent** | 配好 AI 后即可用 L1/L2 模型规划；不配 AI 也能用 L0 规则（0 token、离线） |
| **摄像头** | `📷 摄像头` 按 5 步校准；在 `✨ 更多 → 💛 陪伴专注` 里开「摄像头感知 / 智能识别 / 自动闲聊」 |

> 详细的每一步、字段说明、验证方法与排错都写在上面 7 篇文档里，照着做即可。

---

## 🧭 功能地图

| 模块 | 一句话 |
| --- | --- |
| 形象与表现 | 自研 RuiC-2D 网格模型（默认）/ Live2D 经典备用；16 种表情；动作优先级队列；跟随系统明暗主题与光影；深夜困倦（自动哈欠、眯眼）；毛玻璃气泡与头顶输入舱 |
| 对话与记忆 | 角色设定 v6（可改）、记忆轮数、回复长度上限；长期事实记忆、情绪权重、记忆导出/密码加密导出；鲁迪乌斯专属 / 通用记忆隔离 |
| 陪伴与专注 | 番茄钟 / 学习陪伴（专注静默）、心情打卡、虚拟投喂、文字小游戏、心情卡片 PNG、主动陪伴 |
| 语音 | 内置 Edge 在线语音 / 浏览器语音 / 外部 OpenAI 兼容 TTS；语速、音量、回复语言（跟随 / 中文 / 日语附译文）；语音风格与情绪音调；音色快照 |
| Agent 助手 | L0 规则 + L1/L2 模型规划；8 个白名单工具；执行前确认；识图 OCR、截屏、打开程序、搜索文件、剪贴板、媒体控制 |
| 摄像头与识图 | 本地 MediaPipe 人脸 / 衣物分割 + face-api 表情 + Tesseract.js OCR；5 步校准；隐私开关；画面不上传 |
| 控制中心 | 5 页签：🎨 视觉动效 / 💛 陪伴专注 / 🛠️ 服务权限 / 📦 数据调试 / 📜 协议与声明（日志、备份回滚、文件统计、测试模式、调试控制台）；AI 与声音统一在工具栏 `⚙ 配置` 页 |
| 首启协议 | 四篇法律文档协议门（滚动解锁 + 三项勾选）；接线引导；协议版本变化自动重弹；可随时撤销同意 |

完整说明见 [docs/01-功能介绍.md](docs/01-功能介绍.md)。

---

## 🖥️ 桌面版操作速览

| 操作 | 效果 |
| --- | --- |
| 单击桌宠 | 在气泡正下方弹出同宽毛玻璃输入舱（不自动回复） |
| 双击桌宠 | 部位小互动 + 闲聊 |
| 长按 / 空格 | 按住说话，松开结束；用户说话或发文字会立即打断当前语音 |
| 右键桌宠 | 洛琪希主题菜单（控制中心、AI、声音、Agent、形象、界面、尺寸预设、退出…） |
| 滚轮 | 缩放形象（锁定大小时禁用） |
| `Ctrl+Alt+H` | 老板键：隐藏 / 显示桌宠 |
| `Ctrl+Alt+Shift+X` | 紧急停止 / 恢复自动行为 |
| `Esc` | 关闭面板 / 菜单 / 输入舱 |

**数据存放**：设置、记忆、同意记录保存在本机浏览器存储（`localStorage`）；桌面版日志与语音缓存在 `%APPDATA%\洛琪希桌宠 发行版\`（`logs\desktop.log`、`voice_cache\`）。本软件**没有发布者服务器，不做任何数据回传**，详见 [legal/03-隐私与数据说明.md](legal/03-隐私与数据说明.md)。

---

## ❓ 常见问题（摘）

- **SmartScreen 提示「Windows 已保护你的电脑」？** 安装包未签名，点「更多信息 → 仍要运行」即可。
- **「测试连接」失败？** 检查接口地址是否以 `http(s)://` 开头并以 `/v1` 结尾；本地服务是否已启动；在线 API 是否填了 Key；网页版直连本地服务可能被 CORS 拦截（Ollama 设 `OLLAMA_ORIGINS=*`），桌面版不受此限制。
- **没声音？** 默认 Edge 在线语音需要联网；离线可切「浏览器内置语音」；外部 TTS 请确认地址以 `/v1`（或 `/audio/speech`）结尾且服务允许跨域。
- **重启后又要重走协议门？** 2.4.0 起已修复随机端口导致 `localStorage` 丢失的问题；若仍出现，请确认安装的是最新 2.5.0 安装包且未手动清理应用数据。
- **摄像头没画面 / 识别不准？** 检查 Windows 相机隐私权限与占用；重新校准 5 步流程，必要时手动纠正衣服颜色。

更多见 [docs/07-常见问题-FAQ.md](docs/07-常见问题-FAQ.md)。

---

## ⚖️ 版权、免责与素材

- 本软件为**个人非商业同人作品**，与《无职转生》原作者、插画师、出版社、动画制作委员会及任何官方机构**没有任何关联**，也未获其商业授权或背书。
- 洛琪希·米格路迪亚及《无职转生》相关版权归原作者、插画师与制作委员会所有；若权利人认为不宜使用，请联系删除。
- 本软件**不包含**动画原声、声优录音或官方语音包；语音由你自备的 TTS 合成，与动画声优无关。
- 本地 / 在线 AI 与 TTS 均为第三方服务，其可用性、计费与合规由你与该服务商负责；AI 输出可能出错或编造，请自行核实。
- 完整条款：[用户协议](legal/01-用户协议.md) · [免责声明](legal/02-免责声明.md) · [隐私与数据说明](legal/03-隐私与数据说明.md) · [第三方组件与素材声明](legal/04-第三方组件与素材声明.md) · [使用许可](LICENSE)

**宣传片素材署名**：BGM *"Enchanted Journey"* — Kevin MacLeod (incompetech.com)，Licensed under Creative Commons: By Attribution 4.0 License（https://creativecommons.org/licenses/by/4.0/）；片中洛琪希图片均来自网络公开页面（非 AI 生成），未使用 AI 生成角色图。

---

<div align="center">

**洛琪希 AI 桌宠 · 发行版 2.5.0** ｜ 发布者：茂茂工作室（个人开发者） ｜ [CHANGELOG](CHANGELOG.md)

</div>