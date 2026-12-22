# Naotsun19B/UnrealAIIntegrationPlatform-Document

⭐ 13 · Shell · 推送 2026-12-21 · [GitHub](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-Document) · 个人维护

**让 AI 代理通过 MCP/HTTP 驱动 UE 编辑器与运行时的插件**

Unreal AI Integration Platform（UAIP）是一个 Unreal Engine 插件，让 Claude Code、Codex CLI、Cursor、Windsurf、GitHub Copilot 等 AI 客户端经 MCP 桥接（Python 代理）连接 UE 编辑器与运行时，通过 1,700+ 条语义化命令执行编辑器控制、截图与 JSON 状态观测、PIE 启停与 actor 操作、Gauntlet 测试和多步场景执行，并提供按会话的能力门控与 SafetyPolicy。面向 UE 开发者用于测试、评审与自动化工作流。要求 UE 5.7/5.8、Windows、Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1,300+ UAIP 命令加 420+ Toolset 桥接，覆盖编辑器与运行时控制
- 多传输接入：MCP、HTTP、WebSocket、CLI 同进程可用
- 场景执行支持失败中止、重试与单步超时
- 按会话 Capability 门控与进程级 SafetyPolicy 安全开关

## 适用场景

- 让 AI 客户端自动化执行 UE 编辑器资产与 Blueprint 编辑
- 在 AI 评审流程中捕获截图与 JSON 状态做检查
- 用多步场景命令跑 PIE 冒烟测试与 Gauntlet 测试

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L24: **UnrealAIIntegrationPlatform (UAIP)** is an Unreal Engine plugin that lets AI agents **drive, observe, execute, an
> L26: AI tools such as Claude Code, Codex CLI, Cursor, Windsurf, and GitHub Copilot can connect via the **Model Context P
> L34: - **Multi-transport** — reachable over MCP, HTTP, WebSocket, or CLI from within the same process

## 星数曲线

```mermaid
xychart-beta
    title "Naotsun19B/UnrealAIIntegrationPlatform-Document 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-22"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-14 13 → 2026-12-22 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `a7ad256382cc` · [字段定义](../../DATASET.md)*
