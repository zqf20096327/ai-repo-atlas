# ysunyang4/Nexus

⭐ 541 · TypeScript · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/ysunyang4/Nexus) · [官网](https://blog.ycu.de5.net) · 个人维护

**给 AI 客户端用的本地执行层：任务、记忆与回滚存于本机**

Nexus 是一个本地 AI 代理运行时，将模型推理与本地工具执行分离：通过 MCP 网关连接网页版 AI（浏览器扩展桥接）、本地开源模型（经 OpenCode/Cline 等兼容客户端）与 MCP 编码代理，统一执行文件、终端、Git、ComfyUI/Blender/Unity 等操作。核心机制包括 Action Ledger WAL、检查点回滚、持久任务与记忆、3 个元工具调度 330 个能力、lb_ 令牌的 Read-Only/Read & Write/Full Control 分级权限。提供 Windows/macOS/Linux 桌面安装包，也可从源码构建。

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

- Action Ledger WAL 与检查点回滚机制
- 3 元工具架构调度 330 个规范能力
- lb_ 令牌分级权限（Read-Only / Read & Write / Full Control）
- ChatGPT 内置 OpenAI MCP Tunnel，仅出站连接

## 适用场景

- 让 ChatGPT/Claude Code 等客户端安全执行本地文件与命令
- 用本地 Ollama/LM Studio 模型操作授权工作区
- 编码代理运行出错后通过检查点回滚恢复版本
- 将 ComfyUI、Blender 等桌面软件统一接入 MCP 网关

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L23: **Nexus** separates AI model reasoning from local tool execution. It connects browser-based AI assistants, local op
> L25: Nexus is a local runtime that keeps tasks, memory and rollback state outside the chat window. MCP is one of the way
> L7:  Action Ledger WAL · Checkpoint Rollback · Persistent Tasks · Token Guardrail · 3 Meta-Tools · 330 Canonical Capabil

## 星数曲线

```mermaid
xychart-beta
    title "ysunyang4/Nexus 星数(近 19 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 358 --> 557
    line [374, 406, 431, 452, 478, 493, 496, 505, 510, 513, 516, 526, 527, 528, 534, 536, 537, 541, 541]
```

2026-11-18 374 → 2026-12-11 541（+167）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `38eefe95fac3` · [字段定义](../../DATASET.md)*
