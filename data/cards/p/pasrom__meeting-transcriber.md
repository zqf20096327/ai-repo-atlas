# pasrom/meeting-transcriber

⭐ 297 · Swift · MIT · 推送 2026-12-17 · [GitHub](https://github.com/pasrom/meeting-transcriber) · [官网](https://meetingtranscriber.app) · 个人维护

**macOS 本地会议转写器：录制并离线转写 Teams/Zoom/Webex**

运行于 macOS 菜单栏的应用，自动检测 Teams/Zoom/Webex 通话并双轨录制应用音频与麦克风，经设备端转写（WhisperKit 或 Parakeet TDT v3）与说话人分离（FluidAudio/CoreML）生成 Markdown 会议纪要。纪要生成可接入 Claude Code CLI 或任意 OpenAI 兼容端点，也可关闭仅保存转写文本。全部流程在本机完成，不上传音频。安装走 Homebrew Cask 或源码构建，macOS 14.2+，MIT 许可。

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

- 设备端转写与说话人分离，音频不出本机
- WhisperKit（99+ 语言）与 Parakeet TDT v3（25 种欧洲语言）双引擎可选
- 应用音频+麦克风双轨录制与双轨说话人分离
- 纪要模板系统，支持 Claude Code CLI 或 Ollama/LM Studio 等 OpenAI 兼容 API

## 适用场景

- 法务/医疗等受 NDA 约束的团队需本地留存会议记录
- 离线环境下自动记录并转写线上会议
- 用本地 LLM 按自定义模板生成会议纪要
- 批量导入录音文件转写并做说话人分离

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: > **The local-first meeting transcriber for macOS.** Records Teams, Zoom, and Webex calls, transcribes them on-devic
> L53: - **On-device transcription** — Two engines, selectable in Settings:
> L62: - **AI meeting notes generation** — Structured Markdown via Claude Code CLI, OpenAI-compatible APIs (Ollama, LM Stu

## 星数曲线

```mermaid
xychart-beta
    title "pasrom/meeting-transcriber 星数(近 22 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 242 --> 299
    line [246, 249, 250, 251, 252, 254, 263, 269, 270, 271, 272, 274, 277, 278, 279, 280, 282, 289, 290, 291, 295, 295]
```

2026-11-18 246 → 2026-12-17 295（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5b1ca0cb962a` · [字段定义](../../DATASET.md)*
