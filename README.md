# 你说我写

单页语音转写应用：麦克风实时转写，或上传音频文件生成带时间戳的文稿。界面在 `index.html`，无构建步骤。

## 功能

- **实时转写**：浏览器采集麦克风，PCM 16 kHz 经 WebSocket 送到 Gemini Transcribe Live，边说边出字；中间结果灰色显示，定稿后写入正文。停顿约 6 秒会另起一段。
- **上传转写**：选择本地音频/视频文件，Base64 POST 到转写接口，按句展示时间轴（`mm:ss.xx`）。接口未给时间戳时退化为纯文本。
- **复制 / 清空**：复制当前结果（文件模式会带 `[时间]` 前缀）；清空会话与已选文件。
- 状态角标：离线 / 连接中 / 转写中 / 待转写 / 完成 / 失败。
- 实时模式主按钮有音量波形；文件模式显示文件名与 token 用量。

## 使用

用现代浏览器打开 `index.html`（建议通过 HTTP，不要长期用 `file://`，以免麦克风与剪贴板受限）。

1. 顶部切换 **实时** / **上传**。
2. 实时：点「开始转写」，允许麦克风，说话即可。点「停止转写」结束。
3. 上传：点「选择音频」，选文件后自动上传并转写；可再点文件名换文件。
4. 转写进行中不能切换模式。

支持的常见后缀（其余按浏览器 `type` 或 `application/octet-stream` 上传）：

`wav` `mp3` `m4a` `mp4` `aac` `ogg` `opus` `flac` `webm` `aiff` `pcm`

## 本地预览

需要任意静态服务器，例如：

```bash
npx --yes serve .
```

在 `localhost` / `127.0.0.1` 或用 `file://` 打开时，文件转写会请求已部署的后端：

- 实时：`wss://live.jasonbai.dpdns.org/live`
- 文件：`https://transcribe.jasonbai.dpdns.org/v1/transcribe`

若页面本身托管在该转写域名下，文件接口改为使用当前 `location.origin`。

## 接口与模型

| 模式 | 模型 | 通道 |
|------|------|------|
| 实时 | `gemini-transcribe-live-1` | WebSocket：setup（仅 TEXT、输入音频转写）→ PCM 帧；解析 `setupComplete`、`interimInputTranscription`、`inputTranscription` |
| 上传 | `gemini-transcribe-1` | `POST /v1/transcribe`，JSON：`{ model, mimeType, data }`。优先用返回的 `cues[]`，否则解析 `text`（JSON 片段或 `[时:分:秒] 正文`） |

麦克风侧：回声消除、噪声抑制、自动增益；`ScriptProcessor` 采集后下采样为 16-bit PCM。

## 浏览器

需要麦克风权限、WebSocket、Web Audio。实时转写依赖 `getUserMedia` 与 `AudioContext`。HTTPS 或 localhost 下体验最完整。
