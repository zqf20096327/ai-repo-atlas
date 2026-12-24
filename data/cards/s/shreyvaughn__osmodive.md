# shreyvaughn/osmodive

⭐ 98 · Swift · MIT · 推送 2026-12-22 · [GitHub](https://github.com/shreyvaughn/osmodive) · [官网](https://dive.osmosync.com) · 个人维护

**macOS 语音控制电脑操作 agent，可跑在 Claude/ChatGPT/本地模型上**

语音控制的 macOS computer-use agent：按住快捷键说话，AI 代为点击、输入、滚动。通过 macOS Accessibility 读取控件名称执行操作，需要图片时才请求截图；简单命令不经 AI 调用直接执行。后端可选 Claude Code/Codex CLI 登录、Anthropic API key、本地 Ollama/LM Studio 或任意 OpenAI 格式服务器。语音默认本地识别，Apple silicon 可装 Parakeet；可选接入 Gemini Live/ElevenLabs/OpenAI Realtime 语音模型。需 macOS 13+、Xcode 6.2，README 标注为早期版本并有风险提示。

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

- 语音控制 AI 代为点击、输入、滚动，默认走 macOS Accessibility 读取控件名
- 多后端：Claude plan、ChatGPT plan（Codex CLI）、Ollama/LM Studio 本地模型或 API key
- 本地语音识别，可选 NVIDIA Parakeet（Apple silicon 约 2.5 GB）
- 支持并行请求、Instant mode 分段执行与最长 60 轮/20 分钟的长任务

## 适用场景

- 用手语音操作 Mac 完成打开应用、输入文本等日常任务
- 无障碍场景下免手操作电脑
- 在本地模型上离线运行电脑操作 agent

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Talk to your Mac and AI clicks, types and scrolls for you.** OsmoDive is a voice-controlled computer-use agent for
> L17: - **Your choice of AI:** a Claude plan, a ChatGPT plan, a local model, or an API key.
> L51: Pick it in the OsmoDive window under "AI Model". On first start OsmoDive checks what is already set up on this Mac 

## 星数曲线

```mermaid
xychart-beta
    title "shreyvaughn/osmodive 星数(近 5 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 13 --> 105
    line [20, 46, 73, 95, 98]
```

2026-12-20 20 → 2026-12-24 98（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `9db9959356ce` · [字段定义](../../DATASET.md)*
