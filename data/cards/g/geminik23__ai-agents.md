# geminik23/ai-agents

⭐ 38 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/geminik23/ai-agents) · [官网](https://ai-agents.rs) · 个人维护

**开发者用 YAML 声明式定义并运行 AI agent 的 Rust 框架**

以 Rust 实现的声明式 AI agent 框架：用 YAML 定义 agent 的行为（状态、可复用技能、记忆、多 agent 路由），既可通过 CLI 运行，也可作为 Rust 库嵌入应用并注册自定义工具。运行时负责校验 YAML 结构、执行工具权限与限额控制；工具调用需显式授权，宿主负责文件系统与网络隔离。提供 30 个内置工具、MCP 服务器连接、场景评测与 JSON 用量报告。文档声明其为作者个人维护的独立开源项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YAML 声明 agent 行为，CLI 运行或作为 Rust 库嵌入同一份定义
- 30 个内置工具 ID（文件、git、web_fetch/web_search、http 等）
- 支持托管与本地模型供应商，可连接 MCP 服务器
- 任务画像可暂停提问/审批，并按证据核验完成情况

## 适用场景

- 用 YAML 快速搭建一个可执行仓库改动的编码 agent
- 在 Rust 应用中嵌入带工具权限控制的对话式 agent
- 对多步 agent 工作流做场景评测与用量追踪

## 场景标签

`Agent 框架` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L8: **One YAML = Any Agent.** Define an agent’s behavior in YAML, run it with the CLI, or embed the same definition in a
> L74: - **Define behavior in YAML.** Add states, reusable skills, memory and multi-agent routing as needed. Models interp
> L75: - **Connect models and tools.** Choose hosted or local providers, use built-in tools, connect MCP servers, or regis

## 星数曲线

```mermaid
xychart-beta
    title "geminik23/ai-agents 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-10", "2026-12-29"]
    y-axis "stars" 37 --> 40
    line [39, 38, 38]
```

2026-11-30 39 → 2026-12-29 38（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e9e98f969aa9` · [字段定义](../../DATASET.md)*
