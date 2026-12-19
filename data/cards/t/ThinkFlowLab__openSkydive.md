# ThinkFlowLab/openSkydive

⭐ 142 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/ThinkFlowLab/openSkydive) · [官网](https://thinkflowlab.ai/openskydive/) · 组织维护

**开源桌面代理：用语音/文本/MCP 操控桌面完成任务**

免费桌面代理应用，覆盖 macOS、Windows 和 Linux。用户说出或输入任务后，代理读取各应用的辅助功能树与截图，通过原生驱动替你点击和输入，支持发送/删除/支付等风险步骤前询问、三种模式（Act/Dry run/Guide）与 Esc Esc 中止。模型可任选：默认走 OpenRouter 的 Claude，也可接 Ollama、LM Studio 等本地模型。提供三平台安装包，也可从源码运行（需 uv、Rust、Node.js 等）。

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

- 读取辅助功能树+截图驱动桌面操作，支持跨应用长任务
- 三种模式：Act 执行、Dry run 演示、Guide 引导
- 风险步骤前询问，可限制为每步点击都确认
- 内置 MCP server，Claude Code/Codex/Cursor 等客户端可发起任务

## 适用场景

- 用语音或文字让代理替我填表单、整理邮件
- 接本地 Ollama 模型离线操控桌面
- 让 MCP 客户端把任务下发给桌面代理执行
- 演示模式下先预览步骤再执行敏感操作

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **openSkydive is a free desktop agent for macOS, Windows and Linux.** Say or type a task, and an agent clicks
> L47: The agent is openSkydive's own (v2), built on openJiuwen's `DeepAgent` and the native drivers of
> L49: and screenshots, then clicks and types through those drivers. You pick the model.

## 星数曲线

```mermaid
xychart-beta
    title "ThinkFlowLab/openSkydive 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1 --> 137
    line [12, 91, 126]
```

2026-12-17 12 → 2026-12-19 126（+114）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5a7cc036e390` · [字段定义](../../DATASET.md)*
