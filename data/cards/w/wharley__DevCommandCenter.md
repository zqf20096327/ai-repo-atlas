# wharley/DevCommandCenter

⭐ 21 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/wharley/DevCommandCenter) · [官网](https://www.devcommandcenter.com/) · 个人维护

**本地优先桌面工作台：统一管理多提供商 AI 编码代理**

基于 Rust 与 GPUI 的本地桌面应用，将 Git worktree 隔离工作区、多提供商代理会话、评审与交付流程、终端、用量统计与本地持久化整合在一个原生界面中。核心机制包括 Last Turn Review 与受保护回滚、Pull Request Center（GitHub PR / GitLab MR）、委托子代理会话、托管 MCP 集成、提供商中立的项目技能编译（输出 .claude/skills/、AGENTS.md 等）与端到端加密中继的手机伴侣应用。它不捆绑提供商 CLI，需自行安装并认证 Claude Code、Codex、Cursor、Grok、Gemini、Droid 等 CLI；桌面版本面向 macOS（含 Guarded Undo 等功能的 macOS 限定），源码构建需 Rust、Node.js 22、Yarn、Bun 与 Git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 工作区优先：在隔离 Git worktree 中运行代理任务并保留会话历史与运行时上下文
- 提供商中立：同一界面接入 Claude、Codex、Cursor、Gemini、Grok、Droid 等已安装 CLI，支持会话内提供商切换与交接
- Last Turn Review、委托子代理与 DCC Reviewer 代理构成评审工作流
- 通过端到端加密中继从手机查看并响应代理，另提供仅回环地址的本地 HTTP API

## 适用场景

- 并行管理多个仓库与分支上的 AI 编码代理任务
- 统一评审代理改动、GitHub PR 与 GitLab MR 并执行受控合并
- 按提供商、模型、token 与成本维度统计代理真实用量
- 从手机跟进代理进展并回复需要人工处理的请求

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L11: Dev Command Center (DCC) is a local-first desktop workbench for software
> L36: - **Provider-neutral workflows**: use Claude, Gemini, Codex, Cursor, and other provider integrations from the same 
> L107: Install and authenticate the CLI for each provider you intend to use, on the

## 星数曲线

```mermaid
xychart-beta
    title "wharley/DevCommandCenter 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-24"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-25 20 → 2026-12-24 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7e13fa027e06` · [字段定义](../../DATASET.md)*
