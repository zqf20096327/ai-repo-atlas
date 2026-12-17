# truffle-ai/dexto

⭐ 661 · TypeScript · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/truffle-ai/dexto) · [官网](https://dexto.ai) · 组织维护

**面向开发者的 agent 编排框架与工具包，含 CLI 和 SDK**

Dexto 是一个 agent harness，将 LLM 编排为可执行操作、保持状态与上下文、可恢复错误的 agent。核心机制包括 YAML 配置驱动定义 agent、会话与持久内存管理、MCP 服务器接入（30+ 工具）、子 agent 生成、细粒度权限审批，以及跨 CLI/Discord/Telegram/嵌入应用的运行方式。附带开箱即用的 coding agent 与 Agent Registry（Podcast、Image Editor 等）。运行需 Node.js 20+，模型调用需配置 API key、登录账号或本地模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YAML 配置定义 agent，切换模型无需改代码
- 内置 50+ LLM 支持，支持会话中途切换模型
- MCP 集成（30+ 工具）与 MCPManager SDK
- 多 agent 系统：子 agent 生成、并发控制与统一审批流

## 适用场景

- 用 CLI 或 SDK 构建能执行代码编辑和 shell 命令的编码 agent
- 通过 MCP 服务器把文件、API、浏览器工具接入自己的 agent
- 为 Discord/Telegram 平台接入 agent，或以 REST/SSE API 嵌入自研应用

## 场景标签

`Agent 框架` `多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L53: Dexto is an **agent harness**—the orchestration layer that turns LLMs into reliable, stateful agents that can take 
> L66: - **Configuration-driven**: Define agents in YAML. Swap models and tools without touching code.

## 星数曲线

```mermaid
xychart-beta
    title "truffle-ai/dexto 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-12-03", "2026-12-09", "2026-12-15", "2026-12-17"]
    y-axis "stars" 660 --> 664
    line [661, 663, 662, 661, 661]
```

2026-11-18 661 → 2026-12-17 661（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `2c51a5397eb2` · [字段定义](../../DATASET.md)*
