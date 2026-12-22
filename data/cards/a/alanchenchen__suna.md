# alanchenchen/suna

⭐ 20 · Go · MIT · 推送 2026-12-19 · [GitHub](https://github.com/alanchenchen/suna) · 个人维护

**给开发者的本地优先终端 AI Agent 运行时，隔离子任务并审查工具调用**

Suna 是一个本地优先的通用 AI Agent 运行时：Agent、工具和会话管理运行在用户本机，通过内置 TUI 或官方桌面客户端 Suna App 交互，两者共享同一 daemon 与 `~/.suna` 数据。用户接入 OpenAI、Anthropic 或 OpenAI 兼容模型服务；主 Agent 可用 `spawn` 将子任务委托给其他已配置模型，显式指定上下文与工具白名单，子任务不继承主对话历史。Guard 提供工具调用安全审查（hard checks、smart 模式下 LLM 审查、ask/auto/readonly 模式）；README 明确 Guard 非 OS 沙箱、MCP 工具绕过 Guard 等限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 主 Agent 将子任务委托给不同模型，显式指定上下文与工具 allowlist
- Guard 工具调用审查层：硬检查、smart 模式 LLM 审查、ask/auto/readonly 模式
- 本地后台上下文压缩（compact）减少重复读取
- TUI 与官方桌面客户端 Suna App 连接同一 daemon 与会话状态

## 适用场景

- 在终端让 AI Agent 处理本地文档、代码、诊断与自动化任务
- 让不同模型分工：探索、实现、独立评审
- 需要工具调用确认或只读模式的 Agent 工作流

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A local-first, general-purpose AI agent.**
> L18: Suna runs the Agent, tools, and session management on your machine. Connect OpenAI, Anthropic, or OpenAI-compatible
> L34: Every `spawn` call specifies a model, a self-contained task, and a tool allowlist. Pass only the context and images

## 星数曲线

```mermaid
xychart-beta
    title "alanchenchen/suna 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-23 20 → 2026-12-22 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1d3eaa82f656` · [字段定义](../../DATASET.md)*
