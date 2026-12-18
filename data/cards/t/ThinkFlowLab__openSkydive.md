# ThinkFlowLab/openSkydive

⭐ 126 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/ThinkFlowLab/openSkydive) · [官网](https://thinkflowlab.ai/openskydive/) · 组织维护

**开源桌面代理：语音/文本/MCP 让任意模型操作你的电脑**

openSkydive 是开源的桌面代理应用，覆盖 macOS、Windows 与 Linux X11。用户按快捷键说出或输入任务，代理读取应用的无障碍树与截图，通过原生驱动点击和输入来执行，支持 Act/Dry run/Guide 三种模式、风险步骤前询问、Esc Esc 停止、单应用私有模式与本地任务历史。默认模型经 OpenRouter 调用，也可接入 Ollama、LM Studio 等本地模型；提供 MCP server，可被 Claude Code、Codex、Cursor 等客户端驱动。安装为未签名安装包，源码运行需 uv、Rust、Node.js。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 基于 openJiuwen computer-use，读取无障碍树与截图驱动桌面操作
- 支持 OpenRouter/Anthropic/OpenAI/Google/Ollama/LM Studio 及任意 OpenAI 兼容服务
- 提供 MCP server，可被 Claude Code、Codex、Cursor 等客户端调用
- 风险步骤前询问、Dry run/Guide 模式与私有模式

## 适用场景

- 用语音或一句话让代理在多个应用里完成报销、填表等长流程
- 用本地模型（Ollama/LM Studio）在无网络密钥的情况下自动化桌面操作
- 通过 MCP 让 Claude Code 等客户端发起桌面任务

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5: **openSkydive is a free desktop agent for macOS, Windows and Linux.** Say or type a task, and an agent clicks
> L47: The agent is openJiuwen computer-use. It reads each app's
> L184: - **Any model.** OpenRouter, Anthropic, OpenAI, Google, Ollama, LM Studio, or any OpenAI-compatible server.

## 星数曲线

```mermaid
xychart-beta
    title "ThinkFlowLab/openSkydive 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-18"]
    y-axis "stars" 5 --> 98
    line [12, 91]
```

2026-12-17 12 → 2026-12-18 91（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `af33df0e14f6` · [字段定义](../../DATASET.md)*
