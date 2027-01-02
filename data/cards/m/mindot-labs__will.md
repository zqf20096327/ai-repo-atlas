# mindot-labs/will

⭐ 17 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/mindot-labs/will) · [官网](https://mindot.io) · 组织维护

**持久化自主 agent 认知引擎：40+引擎驱动，LLM 仅为组件**

以 TypeScript/Node 库形式提供的认知架构引擎：40+ 个认知引擎按确定性 tick 时钟持续运转，覆盖能量、睡眠、情绪、记忆、规划、社会认知与自我反思，仅在歧义或高风险时刻调用 LLM。心智状态通过可携带的 PMA 工件在重启间持久化，特征与技能随经验积累。提供六种嵌入面：SDK facade、Discord、WhatsApp、MCP host（Claude Desktop）、MCP 工具作为能力、HTTP sidecar/Docker。要求 Bun ≥ 1.1 或 Node 18+；真实推理需自行配置 provider、model 与 key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 40+ 认知引擎在确定性 tick 时钟上运行，多数 tick 无需 LLM 调用
- PMA 持久化工件支持跨重启恢复心智（含重建保真度评分）
- 六种嵌入面：SDK、Discord、WhatsApp、MCP、HTTP sidecar/Docker
- 十余个 LLM provider 一等支持，默认为零 key 的 mock executive

## 适用场景

- 在 Discord/WhatsApp 服务器中运行一个跨会话记忆的自主 bot
- 在 Node/TS 应用中嵌入持久化 agent 心智
- 通过 MCP 让 Claude Desktop 承载一个持久心智，或让心智调用 MCP 工具
- 用 HTTP sidecar 从 Python/Go/游戏服务器接入同一心智

## 场景标签

`Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: Will is a persistent, autonomous agent built from **40+ cognitive engines** — 38 faculties across seven systems, a l
> L75: Runs anywhere **Node 18+ or Bun** runs (the engine is Node-compatible; Bun is the primary target). **Six surfaces**
> L82: |**MCP host**|Claude Desktop / Claude Code / an IDE|`npx -y @mindot/will mcp`|

## 星数曲线

```mermaid
xychart-beta
    title "mindot-labs/will 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 17]
```

2026-12-04 15 → 2027-01-02 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e4e39af948c9` · [字段定义](../../DATASET.md)*
