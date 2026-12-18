# ThinkFlowLab/openSkydive

⭐ 91 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/ThinkFlowLab/openSkydive) · [官网](https://thinkflowlab.ai/openskydive/) · 组织维护

**开源桌面语音/文本代理：任意模型操控你的电脑**

以屏幕顶部悬浮条形式提供的桌面自动化应用：按快捷键后用语音或文字下达任务，由 openJiuwen computer-use agent 读取应用的无障碍树与截图，通过原生驱动点击与输入完成操作。提供 Act/Dry run/Guide 三种模式，风险步骤前询问确认，Esc Esc 随时停止。通过 OpenAI 兼容端点接入任意模型，内置 MCP server 供 Claude Code、Cursor 等 MCP 客户端发起任务。当前为 alpha（0.1.0），支持 macOS 14+（Apple silicon）、Windows x64 与 Linux X11。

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

- 语音或文字输入，agent 通过无障碍树与截图操控应用
- Act/Dry run/Guide 三种模式，发送/删除/支付前询问确认
- 接入 OpenRouter、Anthropic、OpenAI、Google、Ollama、LM Studio 及任意 OpenAI 兼容端点
- 内置 MCP server，Claude Code/Codex/Cursor 等 MCP 客户端可发起任务

## 适用场景

- 用一句话让 agent 填写报销单、同步表格等桌面流程
- 让 agent 读取图纸在 FreeCAD 中建模并导出 STEP
- 在 MCP 客户端中把桌面任务委托给 openSkydive

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L21: say or type a task, and an agent clicks and types through your apps to do it. The pill shows each step as it
> L24: The agent is openJiuwen computer-use. It reads each app's
> L134: - **Any model.** OpenRouter, Anthropic, OpenAI, Google, Ollama, LM Studio, or any OpenAI-compatible server.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `619c82a02c78` · [字段定义](../../DATASET.md)*
