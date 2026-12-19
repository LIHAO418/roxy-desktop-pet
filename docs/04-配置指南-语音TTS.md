# 04 · 配置指南 · 语音（TTS）

> 桌面应用版内置**轻量 Edge 在线语音**，开箱即用；也可以一键切到**浏览器内置语音**（离线兜底）或**外部 OpenAI 兼容 TTS**（GPT-SoVITS、CosyVoice、openedai-speech、Kokoro-FastAPI、OpenAI TTS…）。
> 本文说明三种引擎的区别、在哪里配置、每个字段填什么、外部 TTS 的接口格式与常见排错。

---

## 1. 三种语音引擎对比

| 引擎 | 面板显示名 | 是否需要联网 | 音色 | 说明 |
| --- | --- | --- | --- | --- |
| **edge** | 微软 Edge 在线语音（桌面版内置 · 推荐） | 需要 | 5 个可选（见下表） | 随包便携 Python 3.10 + edge-tts + 本地缓存；**不监听端口、不常驻**；朗读文本会发送到微软语音服务 |
| **browser** | 浏览器内置语音（离线兜底 · 使用系统声线） | 不需要 | 取决于操作系统 / 浏览器，可能没有日语女声 | 使用 Web Speech API（SpeechSynthesis） |
| **external** | 外部 TTS（OpenAI 兼容接口 · 直连） | 取决于你的服务 | 由你的服务决定 | 直连任何 OpenAI 兼容的 `/audio/speech` 接口 |

> 网页版没有内置 Edge 语音（只有桌面版内置）；本仓库只发布桌面应用版，默认就是 **edge**。

---

## 2. 在哪里配置

| 入口 | 路径 |
| --- | --- |
| **接线引导**（首启） | 协议门之后 →「② 声音」：三选一单选 + Edge 音色下拉 + 试听；选「本地 / 外部 TTS 接口」时出现地址输入框 |
| **声音面板** | 工具栏 `⚙ 配置` →「🔊 声音」段（2.5.0 起 AI 与声音合并为同一页；右键菜单的「声音」入口也打开该页） |
| **重新引导** | `✨ 更多 → 📜 协议与声明 → 重新引导配置 AI 与语音` |

**「⚙ 配置」页「🔊 声音」段字段**：

| 字段 | 说明 |
| --- | --- |
| 语音引擎（发行版） | 下拉三选一：微软 Edge 在线语音 / 浏览器内置语音 / 外部 TTS（OpenAI 兼容接口 · 直连） |
| 音色 | 当前引擎可选音色（Edge 为 5 个下拉；浏览器为系统提供的声线；外部 TTS 由下方「外部 TTS 音色」决定） |
| 外部 TTS 地址 | 仅外部 TTS 显示。可填 `https://api.openai.com/v1` 或你自己的服务地址（如 `http://127.0.0.1:8880/v1`） |
| 外部 TTS API Key | 可留空（本地服务一般不需要） |
| 外部 TTS 模型 | 例如 `tts-1` / `cosyvoice-2` / `fish-speech`，按你的服务要求的模型名填 |
| 外部 TTS 音色 | 例如 `alloy`，或你的克隆音色名（如 GPT-SoVITS 的参考音色名） |
| 语速 | 0.7 – 1.5（步进 0.05，默认 1.0） |
| 音量 | 0 – 1.5（步进 0.05，默认 0.9） |
| 回复语言 | 跟随我说话的语言 / 始终中文 / 始终日语（气泡附中文翻译） |
| 按钮 | 「试听一句」「保存」「关闭」 |

保存后立即生效。选 Edge 时「试听一句」会真实合成并播放「主人，我的声音已经接好了。」。

---

## 3. 方案 A：内置 Edge 在线语音（默认，零配置）

- **开箱即用**：不需要安装任何东西、不需要填地址、Key。桌面版主进程会在需要朗读时按需拉起随包的便携 Python 子进程（`edge-tts`），合成完即退出，**不监听端口、不常驻**。
- **可选音色**（接线引导 / 声音面板）：

  | 音色 ID | 名称 |
  | --- | --- |
  | `zh-CN-XiaoxiaoNeural` | 晓晓 · 中文女声（自然） |
  | `zh-CN-XiaoyiNeural` | 晓伊 · 中文女声（清亮） |
  | `zh-CN-YunxiNeural` | 云希 · 中文男声 |
  | `ja-JP-NanamiNeural` | 七海 · 日语女声 |
  | `ja-JP-KeitaNeural` | 圭太 · 日语男声 |

- **本地缓存**：合成结果会缓存在 `%APPDATA%\洛琪希桌宠 发行版\voice_cache\`，相同文本再次朗读会命中缓存、更快且不重复请求。
- **隐私提示**：Edge 语音会把**要朗读的文本**发送到微软语音服务；如果你不希望文本离开电脑，请选「浏览器内置语音」或本地 TTS。
- **网络要求**：需要能访问微软 Edge 朗读服务；离线时会合成失败——此时可临时切到「浏览器内置语音」兜底。
- **人设说明**：这是通用神经语音，不是洛琪希原声；洛琪希原声需要用 GPT-SoVITS 等自建 TTS，见方案 C。

---

## 4. 方案 B：浏览器内置语音（离线兜底）

- 使用操作系统 / 浏览器自带的语音合成（Web Speech API），完全不联网；
- 音色由系统决定：简体中文 Windows 通常自带中文声线；日语女声不一定有；
- 适用于：断网环境、不想让朗读文本离开电脑、或 Edge 语音暂时不可用时的兜底；
- 不需要填写任何地址。

---

## 5. 方案 C：外部 TTS（OpenAI 兼容 `/audio/speech`）

任何提供 **OpenAI 兼容语音接口**的服务都可以直接接进来。应用实际发出的请求如下：

```
POST {外部 TTS 地址}/audio/speech        ← 若地址不以 /audio/speech 结尾会自动补上
Content-Type: application/json
Authorization: Bearer {外部 TTS API Key}  ← 仅在填了 Key 时携带

{
  "model":           "{外部 TTS 模型}",
  "input":           "要朗读的文本",
  "voice":           "{外部 TTS 音色}",
  "response_format": "wav"
}
```

成功时服务应返回音频二进制（`audio/wav` 或 `audio/mpeg` 等，按返回的 Content-Type 播放）。

### 5.1 可直接对接的服务示例

| 服务 | 外部 TTS 地址填什么 | 模型 / 音色 | 说明 |
| --- | --- | --- | --- |
| **OpenAI 官方 TTS** | `https://api.openai.com/v1` | 模型 `tts-1`（或 `tts-1-hd`、`gpt-4o-mini-tts`），音色 `alloy` / `nova` / `shimmer`… | Key 填 OpenAI API Key；按量计费 |
| **openedai-speech**（本地，OpenAI 兼容） | `http://127.0.0.1:8000/v1` | 按该服务配置的模型名（常见 `tts-1`、`tts-1-hd`）与音色名 | [github.com/matatonic/openedai-speech](https://github.com/matatonic/openedai-speech) |
| **Kokoro-FastAPI**（本地，OpenAI 兼容） | `http://127.0.0.1:8880/v1` | 模型 `kokoro`，音色按其音色列表（如 `af_heart` 等） | [github.com/remsky/Kokoro-FastAPI](https://github.com/remsky/Kokoro-FastAPI) |
| **GPT-SoVITS**（洛琪希原声同款技术栈） | 需先**转接为 OpenAI 兼容** `/audio/speech`（见 5.2） | 模型任意（如 `tts-1`）；音色填你的参考音色名 | [github.com/RVC-Boss/GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS) |
| **CosyVoice**（本地） | 需先转接为 OpenAI 兼容 `/audio/speech` | 模型 `cosyvoice-2` 等（按你的网关） | [github.com/FunAudioLLM/CosyVoice](https://github.com/FunAudioLLM/CosyVoice) |
| 其他在线 TTS（Fish Speech / Azure / 自建网关…） | 填对方提供的 OpenAI 兼容地址 | 按服务商文档 | 只要协议一致即可 |

### 5.2 关于 GPT-SoVITS 原声（洛琪希语音包）

- 桌面应用版**不打包** GPT-SoVITS 语音模型（体积很大，且涉及角色音色素材，不随发行包分发）。
- 如果你自己搭了 GPT-SoVITS 的推理服务（它原生提供 `POST /tts`，返回 wav），需要用一个很小的转接层把它包装成 `POST /v1/audio/speech`（接收 `{model, input, voice, response_format}` 并转发到 GPT-SoVITS 的 `/tts`），再把地址填到「外部 TTS 地址」。
- 接线引导的 TTS 提示里也给出了 GPT-SoVITS、CosyVoice、openedai-speech、Kokoro-FastAPI 的 GitHub 地址。

### 5.3 跨域（CORS）与网络

- 外部 TTS 是从应用的页面环境直接 `fetch` 的：**如果服务不返回 CORS 允许头，请求会被拦截**（表现为 `Failed to fetch` / `外部 TTS 请求失败`）。
- 解决：给你的 TTS 服务 / 转接层加上 `Access-Control-Allow-Origin: *`（以及允许 `Content-Type`、`Authorization` 头）；本地服务一般很容易开。
- 本地服务（`127.0.0.1` / `localhost`）同样需要允许跨域。
- 建议先用「试听一句」验证；也可以先用 PowerShell 直接测你的服务是否能返回音频。

---

## 6. 语音路由（2.4.x 位于控制中心 `🎤 语音路由` 页；2.5.0 起「更多」页签精简，不再单独列出该页签）

- **情绪音调与语音风格**：平时闲聊 / 温柔教学 / 小声深夜等预设；开心时语速略快、低落时放慢、困倦时更低——朗读随回复情绪微调。
- **音色快照预设**：把当前音色配置存成快照，随时应用 / 删除。
- **多模型自动分流与额度**：按场景选择语音引擎 / 模型并估算用量。
- **剪贴板速读**：把剪贴板文本交给洛琪希朗读 / 解释 / 翻译。

---

## 7. 常见问题排查

| 现象 | 可能原因 | 解决 |
| --- | --- | --- |
| 完全没声音 | 系统 / 应用音量被静音；Windows 音量合成器里该应用音量为 0 | 检查系统音量与音量合成器；`⚙ 配置 → 🔊 声音` 把音量调回 0.9 |
| Edge 语音失败 / 一直转圈 | 没联网、网络访问微软服务被拦、或缓存损坏 | 确认能上网后重试；删掉 `%APPDATA%\洛琪希桌宠 发行版\voice_cache\` 后再试；或临时切到「浏览器内置语音」 |
| 浏览器语音没有日语女声 / 声音很怪 | 系统只装了有限的中文声线 | 这是系统声线限制；改用 Edge 语音或外部 TTS |
| 外部 TTS 报 `当前语音引擎不可用` | 选了「外部 TTS」但「外部 TTS 地址」没填 / 没保存 | 填好地址并点「保存」 |
| 外部 TTS 报 `HTTP 404` | 地址没到 `/v1`（或服务路径不同） | 一般填 `http://127.0.0.1:端口/v1`，应用会自动补 `/audio/speech`；也可直接填完整 `.../v1/audio/speech` |
| 外部 TTS 报 `HTTP 401` | Key 错 / 没填 / 服务不需要 Key 却填了 | 核对 Key；本地服务把 Key 留空 |
| 外部 TTS 报 `Failed to fetch` / 网络请求失败 | 服务没启动、端口不对、**服务未允许跨域（CORS）** | 启动服务；确保返回 `Access-Control-Allow-Origin`；核对端口 |
| 外部 TTS 返回错误 JSON 而不是音频 | 服务不兼容 OpenAI `/audio/speech` 协议 | 用转接层包装成 OpenAI 兼容格式 |
| 语音太长 / 被截断 | `回复长度上限` 太大或模型输出太长 | 在 `⚙ 配置 → 🤖 AI 大脑` 调小「回复长度上限（tokens）」 |
| 说话被自己打断 | 用户发文字 / 说话会立即打断当前朗读（设计如此） | 正常行为 |
| 延迟大 | 在线 TTS 或模型首包慢 | Edge 语音会缓存；外部 TTS 可换更快的本地服务；本地模型注意显存占用 |

更通用的排错（日志在哪看等）见 [07-常见问题-FAQ.md](07-常见问题-FAQ.md)。