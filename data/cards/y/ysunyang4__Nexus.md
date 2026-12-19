# ysunyang4/Nexus

⭐ 561 · TypeScript · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/ysunyang4/Nexus) · [官网](https://blog.ycu.de5.net) · 个人维护 · 中文 README

**AI agent 的本地执行运行时：任务/记忆/检查点存本机，支持回滚**

Nexus 将 AI 模型推理与本地工具执行分离：通过 MCP 网关连接浏览器端 AI 助手、本地开源模型与 MCP 编码客户端，接入 ComfyUI、Blender、Unity、Playwright、Git、终端等执行环境。核心机制包括 Action Ledger WAL、检查点回滚、持久化任务与记忆、token 权限分级（Read-Only/Read & Write/Full Control）与 3 个元工具架构。桌面版提供安装包，也可从源码构建；MacOS 构建未公证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3 元工具架构下统一发现与执行 330 个 MCP 能力
- Action Ledger WAL 与检查点回滚，任务状态不随对话丢失
- lb_ token 权限分级（Read-Only / Read & Write / Full Control）
- WebAgent 浏览器扩展把网页版 AI 连到本地运行时

## 适用场景

- 让 ChatGPT/Gemini 等网页 AI 在本地授权工作区执行文件与脚本操作
- 在本地代码工作区做带回滚的自动化编码任务
- 用 Ollama/LM Studio 本地模型通过 MCP 客户端操作桌面软件

## 场景标签

`浏览器自动化` `推理引擎` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L25: **Nexus** separates AI model reasoning from local tool execution. It connects browser-based AI assistants, local op
> L27: Nexus is a local runtime that keeps tasks, memory and rollback state outside the chat window. MCP is one of the way
> L30: - **Universal Connectivity** — Connect supported web AI assistants, local LLMs, and native MCP clients.

## 星数曲线

```mermaid
xychart-beta
    title "ysunyang4/Nexus 星数(近 24 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 418 --> 574
    line [431, 452, 478, 493, 496, 505, 510, 513, 516, 526, 527, 528, 534, 536, 537, 541, 544, 548, 549, 551, 550, 551, 554, 561]
```

2026-11-20 431 → 2026-12-19 561（+130）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `439bca5b61d5` · [字段定义](../../DATASET.md)*
