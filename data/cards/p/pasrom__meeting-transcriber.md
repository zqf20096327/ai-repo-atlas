# pasrom/meeting-transcriber

⭐ 280 · Swift · MIT · 推送 2026-12-06 · [GitHub](https://github.com/pasrom/meeting-transcriber) · [官网](https://meetingtranscriber.app) · 个人维护

**macOS 本地会议转录工具：自动录制 Teams/Zoom/Webex 并生成纪要**

面向 macOS 的菜单栏应用，检测到 Teams、Zoom 或 Webex 通话时自动录制，在设备端完成转录与说话人分离，并借助用户自己的 Claude Code CLI 或 OpenAI 兼容 API（如 Ollama、LM Studio）生成 Markdown 会议纪要。提供双引擎转录（WhisperKit、Parakeet TDT v3）、双轨说话人分离、自定义词表、语音识别与 Notion 导出。需要 macOS 14.2+，并要求配置一种摘要模型接入方式。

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

- 自动检测 Teams/Zoom/Webex 通话并开始录制（基于 power assertion，无需屏幕录制权限）
- 双引擎设备端转录：WhisperKit（99+ 语言）与 Parakeet TDT v3（25 种欧盟语言）
- FluidAudio 说话人分离，支持最多 8 人的重叠说话模式
- 纪要生成支持 Claude Code CLI、Ollama、LM Studio 等任意 OpenAI 兼容端点

## 适用场景

- 录制线上会议并自动生成结构化会议纪要
- 音频不能离开本机的保密会议转录（法务、医疗、NDA 场景）
- 从已保存的转录文本补生成会议纪要
- 导入 WAV/MP3 等多格式音频做转录与说话人分离

## 场景标签

`语音识别` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: > **The local-first meeting transcriber for macOS.** Records Teams, Zoom, and Webex calls, transcribes them on-devic
> L62: - **AI meeting notes generation** — Structured Markdown via Claude Code CLI, OpenAI-compatible APIs (Ollama, LM Stu

## 星数曲线

```mermaid
xychart-beta
    title "pasrom/meeting-transcriber 星数(近 23 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 209 --> 286
    line [215, 233, 234, 236, 240, 241, 243, 246, 249, 250, 251, 252, 254, 263, 269, 270, 271, 272, 274, 277, 278, 279, 280]
```

2026-11-07 215 → 2026-12-07 280（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `179ab9b998a5` · [字段定义](../../DATASET.md)*
