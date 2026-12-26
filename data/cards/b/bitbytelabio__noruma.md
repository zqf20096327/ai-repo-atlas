# bitbytelabio/noruma

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/bitbytelabio/noruma) · 组织维护

**Rust 编写的 Agent 运行框架 SDK 与多账号 OAuth 网关**

为 RedTeam Platform 提供 agent 核心的 Rust SDK：一个 Session 提供模型接入、工具箱（文件/搜索/shell/MCP）、权限流水线与硬预算（轮次/时长/上下文/token），并驱动工具调用循环直到任务完成或预算触发。附带本地网关，将多个 Claude Code Max 与 ChatGPT 账号的 OAuth 订阅聚合为 Anthropic/OpenAI 兼容端点，按剩余配额排序、会话粘滞、429/401/403 时轮换。上下文侧提供自动压缩与 NOA 压缩引擎。面向需要长时间运行、多账号调度 agent 的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 流式工具循环 SDK：只读工具并行、变更工具串行，含权限、hooks、MCP、计划模式、记忆与技能
- 多账号 OAuth 网关：配额感知排序、会话固定与 429/401/403 轮换
- Provider trait 支持 Anthropic（API key 与 Claude Code OAuth）、OpenAI Chat/Responses/Codex
- 纯 Rust、默认禁用 unsafe、单一静态二进制，SQLite/PostgreSQL 存储可选

## 适用场景

- 为长时间运行的自主 agent 设置轮次、时间与 token 预算
- 用多个 LLM 订阅账号池化承载团队/CI 的模型请求
- 通过 MCP 与权限流水线受控地给 agent 接入文件、shell 与浏览器工具

## 场景标签

`Agent 框架` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: Agent Harness SDK + multi-account OAuth gateway for LLM subscriptions.
> L17: noruma is the engine every agent on the **RedTeam Platform** runs on. One `Session` gives an agent a model, a toolb
> L41: - **OAuth gateway**: many accounts behind one local Anthropic- and OpenAI-compatible endpoint, with session pinning

## 星数曲线

```mermaid
xychart-beta
    title "bitbytelabio/noruma 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `72f72273c4b2` · [字段定义](../../DATASET.md)*
