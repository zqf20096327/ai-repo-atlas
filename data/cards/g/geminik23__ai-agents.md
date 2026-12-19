# geminik23/ai-agents

⭐ 38 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/geminik23/ai-agents) · [官网](https://ai-agents.rs) · 个人维护

**Rust 声明式 AI agent 框架：YAML 定义即运行**

用 YAML 声明 agent 行为（system_prompt、模型与协议、状态、技能、记忆、多 agent 路由），通过 CLI 校验并运行，或在 Rust 应用中以库形式嵌入同一份定义并注册自己的工具。提供 30 个内置工具 ID（文件、git、web、命令执行等），支持接入托管或本地模型、连接 MCP 服务器，任务 profile 可暂停等待用户确认并依据证据核验完成情况。运行时校验结构与工具权限，但工具授权非操作系统级沙箱，隔离由宿主负责。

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

- YAML 声明 agent，同一份定义可在 CLI 与 Rust 应用中复用
- 30 个内置工具 ID（文件读写、git、web_fetch/web_search、command 等）
- 支持托管或本地模型、MCP 服务器接入与自定义 Rust 工具实现
- 任务 profile 支持人工确认暂停与基于证据的完成度核验、场景评测

## 适用场景

- 用一份 YAML 定义并运行编码 agent 修改仓库代码并跑测试
- 在 Rust 应用中嵌入带自定义工具与数据的对话 agent
- 通过对话完成订单增删改查等流程并用 API 读回核验

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L8: **One YAML = Any Agent.** Define an agent’s behavior in YAML, run it with the CLI, or embed the same definition in a
> L76: - **Define behavior in YAML.** Add states, reusable skills, memory and multi-agent routing as needed. Models interp
> L77: - **Connect models and tools.** Choose hosted or local providers, use built-in tools, connect MCP servers, or regis

## 星数曲线

```mermaid
xychart-beta
    title "geminik23/ai-agents 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-12-10", "2026-12-19"]
    y-axis "stars" 37 --> 40
    line [39, 38, 38]
```

2026-11-20 39 → 2026-12-19 38（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `cf76b482f490` · [字段定义](../../DATASET.md)*
