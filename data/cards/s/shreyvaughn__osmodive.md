# shreyvaughn/osmodive

⭐ 126 · Swift · MIT · 推送 2026-12-31 · [GitHub](https://github.com/shreyvaughn/osmodive) · [官网](https://dive.osmosync.com) · 个人维护

**macOS 语音控制计算机操作代理，AI 代你点击输入**

开源的 macOS 语音控制 computer-use 代理：按住快捷键说出指令，AI 通过 macOS Accessibility 读取控件名称并代用户点击、输入、滚动；简单命令不经 AI 调用直接执行，需要时可选让 AI 请求一次截图。可运行于已有 Claude 计划（经 Claude Code）、ChatGPT 计划（经 Codex CLI）、本地模型（Ollama/LM Studio）或任意 OpenAI 格式 API，API key 存于 macOS keychain。需 macOS 13+、Xcode/Swift 6.2 源码安装，默认开启"危险步骤先询问"。为早期版本，README 提示可能出错且网页文本可能误导 AI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 语音指令驱动 AI 代用户点击、输入、滚动（macOS Accessibility）
- 多种后端：Claude 计划、ChatGPT 计划、Ollama/LM Studio 本地模型、OpenAI 格式 API key
- 简单命令不经 AI 调用，优先读控件名称、仅在需要时请求图片
- 默认本地语音识别（Apple silicon 可装 NVIDIA Parakeet），可外接 Gemini Live/ElevenLabs/OpenAI Realtime

## 适用场景

- 双手不便时用语音操作 Mac 完成点击与输入
- 用已有 Claude/ChatGPT 订阅驱动桌面自动化任务
- 本地模型离线运行计算机代理以减少数据外发

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Talk to your Mac and AI clicks, types and scrolls for you.** OsmoDive is a voice-controlled computer-use agent for
> L17: - **Your choice of AI:** a Claude plan, a ChatGPT plan, a local model, or an API key.
> L64: |Local model|Ollama or LM Studio, running on this Mac|Free|Beta. See Local models|

## 星数曲线

```mermaid
xychart-beta
    title "shreyvaughn/osmodive 星数(近 12 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 10 --> 136
    line [20, 46, 73, 95, 98, 104, 108, 113, 117, 121, 126, 126]
```

2026-12-20 20 → 2027-01-01 126（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `7a8fe408e39f` · [字段定义](../../DATASET.md)*
