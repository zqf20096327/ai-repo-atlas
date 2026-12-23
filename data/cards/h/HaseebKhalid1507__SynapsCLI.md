# HaseebKhalid1507/SynapsCLI

⭐ 63 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/HaseebKhalid1507/SynapsCLI) · 个人维护

**终端内的多 Agent 运行时：并行编排与自治监督**

以 Rust 编写的单二进制（约 32 MB）终端 Agent 运行时，通过共享后台 daemon 管理会话：会话可跨窗口存续、多个终端可附加同一会话协同操控、命名子 Agent 并行运行。支持订阅 OAuth、API key、云端路由与本地模型等多种接入方式，凭据由 broker 管理、Agent 只获得短期作用域令牌。提供扩展（任意语言 JSON-RPC）、MCP、TUI/管道/JSON-RPC 三种使用形态；README 自述无沙箱，工具以当前用户权限运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 后台 daemon 管理会话，多终端附加同一会话并可中途接管
- 命名子 Agent 并行编排，可对单个 Agent 中途转向
- 支持订阅 OAuth/API key/云路由/本地模型，凭据由 broker 发放短期令牌
- 任意语言扩展进程隔离运行，MCP 与 JSON-RPC/daemon socket 嵌入

## 适用场景

- 在终端中以多 Agent 并行方式完成编码与运维任务
- 脚本或 CI 中通过 synaps chat/rpc 调用 Agent 引擎
- 接入本地 Ollama 等模型运行不依赖云端的 Agent 会话

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L10:  Run a crew of AI agents in your terminal, on any model, from one ~32 MB binary.
> L76: - **Any model.** Claude, Codex, Grok, Copilot, Gemini, Kimi, Meta Muse, Azure, Bedrock, Vertex, any OpenAI-compatib
> L133: |`synaps rpc`|JSON-RPC over stdio, to embed the engine in other software|

## 星数曲线

```mermaid
xychart-beta
    title "HaseebKhalid1507/SynapsCLI 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-23"]
    y-axis "stars" 59 --> 65
    line [60, 61, 62, 63, 64, 63, 63]
```

2026-11-24 60 → 2026-12-23 63（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `631286372314` · [字段定义](../../DATASET.md)*
