# pasrom/meeting-transcriber

⭐ 306 · Swift · MIT · 推送 2026-12-31 · [GitHub](https://github.com/pasrom/meeting-transcriber) · [官网](https://meetingtranscriber.app) · 个人维护

**给需要本地会议记录的人：在 Mac 上录制并转录 Teams/Zoom/Webex 通话**

Swift 编写的 macOS 菜单栏应用，自动检测并录制 Teams、Zoom、Webex 通话（也可录制浏览器会议与其他应用），在本机完成语音转录与说话人分离（FluidAudio），生成 Markdown 会议纪要或仅保存转录文本。转录引擎为 WhisperKit、Parakeet 或 Cohere Transcribe 2.0（首次运行下载模型）。纪要可由本地模型（Ollama/LM Studio）、用户自己的 Claude CLI 或任意 OpenAI 兼容 API 生成，默认不发送任何内容。需要 Apple Silicon Mac 与 macOS 14.2+，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本机转录三引擎：WhisperKit（99 种语言）、Parakeet（25 种欧洲语言）、Cohere Transcribe 2.0（beta，14 种语言）
- 通话与麦克风双轨分开录制，FluidAudio 在本机做说话人区分与已知名声识别
- 纪要生成可选 Claude CLI、Ollama/LM Studio 本地模型或任意 OpenAI 兼容 API
- 无账号、无遥测、无自有服务器；支持 Notion 导出、Obsidian 钩子、实时字幕与音视频文件导入

## 适用场景

- 受 NDA、法务或医疗场景限制、不能让会议音频上传到第三方服务的团队
- 本地运行 Ollama/LM Studio 模型来生成会议纪要
- 会后自动保存带说话人标注的转录文本到 Downloads 目录

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: > **A native macOS menu bar app that records your Teams, Zoom and Webex calls and transcribes them on your Mac.** It
> L85: - **Transcribes on your Mac** with one of three engines:
> L89: - **Tells speakers apart** and recognizes known voices in later meetings, on your Mac with FluidAudio

## 星数曲线

```mermaid
xychart-beta
    title "pasrom/meeting-transcriber 星数(近 17 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 271 --> 309
    line [274, 277, 278, 279, 280, 282, 289, 290, 291, 295, 297, 298, 299, 301, 305, 306, 306]
```

2026-12-03 274 → 2027-01-02 306（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `08355b12f8ee` · [字段定义](../../DATASET.md)*
