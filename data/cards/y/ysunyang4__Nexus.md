# ysunyang4/Nexus

⭐ 528 · TypeScript · AGPL-3.0 · 推送 2026-12-02 · [GitHub](https://github.com/ysunyang4/Nexus) · [官网](https://blog.ycu.de5.net) · 个人维护

**AI agent 的本地执行运行时：任务、记忆与回滚留在自己机器上**

Nexus 将 AI 模型推理与本地工具执行分离：提供 Action Ledger WAL、检查点回滚、持久任务与项目记忆、令牌权限守卫，并通过 3 个通用元工具（发现/执行/脚本）暴露 332 项能力，统一连接 ComfyUI、Blender、Unity、Playwright、Git、终端与外部 MCP 服务器。接入方式包括桌面安装包（Windows/macOS/Linux）、WebAgent 浏览器扩展桥接网页 AI，以及 MCP 客户端配置；也可从源码构建（需 Node.js>=24、pnpm>=10、Rust）。适合希望在本地托管 agent 执行环境的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3 个元工具暴露 332 项能力，降低上下文开销
- Action Ledger WAL 与检查点回滚机制
- 桌面安装包 + WebAgent 浏览器扩展 + MCP 网关多种接入
- 本地令牌与工作区权限控制（Read-Only 默认）

## 适用场景

- 让 ChatGPT/DeepSeek 等网页 AI 直接操作本地工作区文件
- 为 Claude Code、Cursor 等 MCP 客户端提供统一本地执行环境
- AI 编码工作流中的多文件编辑与版本回滚
- 通过 MCP 统一驱动 ComfyUI/Blender/Unity 等创意软件

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L25: Nexus is a local runtime that keeps tasks, memory and rollback state outside the chat window. MCP is one of the way
> L29: - **Execution Intelligence** — Discover, compose, and execute tools through a context-efficient 3-meta-tool archite
> L44: |**Claude Code**|Streamable HTTP MCP|One-line `claude mcp add` setup|

## 星数曲线

```mermaid
xychart-beta
    title "ysunyang4/Nexus 星数(近 14 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 359 --> 543
    line [374, 406, 431, 452, 478, 493, 496, 505, 510, 513, 516, 526, 527, 528]
```

2026-11-18 374 → 2026-12-04 528（+154）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `f62a57760e1b` · [字段定义](../../DATASET.md)*
