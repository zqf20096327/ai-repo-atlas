# shreyvaughn/osmodive

⭐ 73 · Swift · MIT · 推送 2026-12-21 · [GitHub](https://github.com/shreyvaughn/osmodive) · [官网](https://dive.osmosync.com) · 个人维护

**macOS 语音操控电脑的 computer-use agent，支持 Claude/ChatGPT/本地模型**

OsmoDive 是一款 macOS 语音控制计算机使用代理：按住右 Option 说话（或免提模式），由 AI 代为点击、输入和滚动。通过 macOS Accessibility API 读取控件名称，默认不做 AI 调用即可执行简单命令；可按需请求截图。支持 Claude 计划（经 Claude Code）、ChatGPT 计划（经 Codex CLI）、本地模型（Ollama/LM Studio）或任意 OpenAI 格式 API。含风险步骤确认模式、眼球追踪（实验性）、多请求并行。README 自述为早期版本，可能出错。需 macOS 13+、Xcode Swift 6.2 从源码安装。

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

- 语音控制 AI 代为点击、输入、滚动，免提与多请求并行
- 四种 AI 接入：Claude 计划、ChatGPT 计划、本地模型（Ollama/LM Studio）、API key
- 默认通过 Accessibility 名称操作，仅需要时请求截图；语音在本地处理
- 风险步骤确认、密码框与危险 shell 拒绝等代码级安全规则

## 适用场景

- 语音让 AI 在 Mac 上打开应用、填写表单、滚动页面
- 免提交互场景下操控电脑
- 用已有 Claude/ChatGPT 订阅驱动桌面自动化任务

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Talk to your Mac and AI clicks, types and scrolls for you.** OsmoDive is a voice-controlled computer-use agent for
> L17: - **Your choice of AI:** a Claude plan, a ChatGPT plan, a local model, or an API key.

## 星数曲线

```mermaid
xychart-beta
    title "shreyvaughn/osmodive 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 15 --> 78
    line [20, 46, 73]
```

2026-12-20 20 → 2026-12-22 73（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a8829db6575b` · [字段定义](../../DATASET.md)*
