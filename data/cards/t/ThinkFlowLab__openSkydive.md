# ThinkFlowLab/openSkydive

⭐ 244 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/ThinkFlowLab/openSkydive) · [官网](https://thinkflowlab.ai/openskydive/) · 组织维护 · 中文 README

**开源桌面 agent：语音/文本/MCP 驱动电脑执行任务**

面向 macOS、Windows 和 Linux 的免费桌面 agent：用户说出或输入任务，agent 通过读取应用的无障碍树和截图、驱动原生接口来点击与输入，跨应用完成任务；提供屏幕顶部悬浮输入条、敏感操作前确认、鼠标触碰暂停等机制。模型可自选，包括本地 Ollama/LM Studio 或经 OpenRouter 的云端模型；Claude Code 等 MCP 客户端也能通过其 MCP server 驱动它。安装包为 macOS DMG、Windows setup .exe、Linux .deb，安装包未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持语音、文本与 MCP 三种任务输入方式，覆盖 macOS/Windows/Linux
- 自研 agent (v2) 基于 openJiuwen DeepAgent，一次模型调用执行多步操作
- 可接入任意模型，含本地 Ollama/LM Studio（无需 API key）
- 提供 MCP server，供 Claude Code/Codex/Cursor 等客户端调用

## 适用场景

- 用一句话让 agent 跨应用填表、归档邮件、提交报销
- 在支付、发送、删除等操作前让 agent 先向用户确认
- 让 Claude Code 等 MCP 客户端通过工具直接操控桌面任务
- 用本地模型在自有电脑上运行桌面自动化

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L7: **openSkydive is a free desktop agent for macOS, Windows and Linux.** Say or type a task, and an agent clicks
> L62: The agent is openSkydive's own (v2), built on openJiuwen's `DeepAgent` and the native drivers of
> L64: and screenshots, then clicks and types through those drivers. You pick the model.

## 星数曲线

```mermaid
xychart-beta
    title "ThinkFlowLab/openSkydive 星数(近 7 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 0 --> 267
    line [12, 91, 126, 142, 166, 214, 244]
```

2026-12-17 12 → 2026-12-23 244（+232）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `75651ff2f3e5` · [字段定义](../../DATASET.md)*
