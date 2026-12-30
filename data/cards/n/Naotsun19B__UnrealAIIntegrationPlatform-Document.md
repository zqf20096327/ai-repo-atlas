# Naotsun19B/UnrealAIIntegrationPlatform-Document

⭐ 13 · Shell · 推送 2026-12-29 · [GitHub](https://github.com/Naotsun19B/UnrealAIIntegrationPlatform-Document) · 个人维护

**让 AI agent 通过语义命令操控 Unreal Engine 编辑器与运行时的插件**

UnrealAIIntegrationPlatform（UAIP）是一个 Unreal Engine 插件，通过 MCP、HTTP、WebSocket、CLI 等传输方式向 AI 客户端暴露 1,700+ 条结构化语义命令，使 Claude Code、Codex CLI、Cursor 等工具能打开/保存资产、编辑 Blueprint、操作 Actor、控制 PIE、截屏观测状态、执行带超时与重试的多步场景。面向 UE 5.7–5.9、Windows 平台的 UE 开发者与测试工作流。提供免费的 Demo 二进制（功能受限、带水印）与 Fab 上的 Pro 完整版（含源码）。MCP Bridge 为独立分发的 Python 代理，需 Python 3.10+。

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

- 1,300+ UAIP 命令加 420+ Toolset 桥接，覆盖编辑器与运行时操作
- 通过 MCP/HTTP/WebSocket/CLI 多传输方式接入 AI 客户端
- 运行时可观测 AI 角色感知、行为树/StateTree 节点、导航与网络复制状态
- 按会话 Capability 门控与进程级 SafetyPolicy 安全开关

## 适用场景

- 用 AI agent 执行 UE 编辑器资产审查与自动化测试
- 在 PIE 中做冒烟测试、断言 Actor 属性与 UI 自动化
- 让 AI 客户端通过 MCP 配置接入 UE 工作流进行结对编程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L24: **UnrealAIIntegrationPlatform (UAIP)** is an Unreal Engine plugin that lets AI agents **drive, observe, execute, an
> L34: - **Multi-transport** — reachable over MCP, HTTP, WebSocket, or CLI from within the same process
> L58: UAIP ships in two forms: a free **Demo** build and the **Pro** version on Fab.

## 星数曲线

```mermaid
xychart-beta
    title "Naotsun19B/UnrealAIIntegrationPlatform-Document 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-30"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-14 13 → 2026-12-30 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b44bc594fe17` · [字段定义](../../DATASET.md)*
