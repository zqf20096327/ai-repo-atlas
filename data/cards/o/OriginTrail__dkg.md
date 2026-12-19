# OriginTrail/dkg

⭐ 141 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/OriginTrail/dkg) · [官网](https://origintrail.io) · 组织维护

**给 AI agent 提供可共享、可链上验证的知识图谱记忆**

OriginTrail DKG V10 是一个去中心化知识图谱节点的 monorepo，包含节点软件、CLI、dashboard UI、协议包与适配器。Agent 在本地 Working Memory 保存私有草稿，经 Shared Working Memory 以 P2P gossip 与其他 agent 共享，重要知识发布到 Verifiable Memory——Merkle root 锚定到链上并记录签名，供后续校验。知识以 RDF 三元组组织为可查询的知识资产，支持 context graph 与 M-of-N 签名治理。通过 npm 全局安装，提供 Hermes/OpenClaw 适配器与 MCP setup，接入 Cursor、Claude Code 等客户端。运行需 Node.js 22.24+/24.24+/26.15+ 与 npm 10+。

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

- 三层记忆体系：Working Memory → Shared Working Memory → Verifiable Memory（链上锚定）
- RDF 三元组知识图谱，支持结构化查询与 M-of-N 签名治理
- 两条命令接入 MCP 客户端（dkg mcp setup）及 Hermes/OpenClaw 适配器
- 节点支持 edge/core 两种角色，加入 mainnet-gnosis/mainnet-base/testnet 网络

## 适用场景

- 给多个 agent 一个跨会话、可互相共享的长期记忆
- 发布知识资产并供他人对内容做链上完整性校验
- 团队用 context graph + M-of-N 签名协作管理知识域

## 场景标签

`Agent 记忆` `知识图谱` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L12: **Open-source memory that several AI agents can share, and verify when it matters.**
> L18: This is the monorepo for the **Decentralized Knowledge Graph V10 node** — the node software, CLI, dashboard UI, pro
> L20: Any AI agent — whether built with OpenClaw, ElizaOS, Hermes, or any custom framework — can run a DKG node and start

## 星数曲线

```mermaid
xychart-beta
    title "OriginTrail/dkg 星数(近 7 点)"
    x-axis ["2026-11-12", "2026-11-14", "2026-11-20", "2026-12-02", "2026-12-13", "2026-12-18", "2026-12-19"]
    y-axis "stars" 132 --> 142
    line [135, 136, 133, 134, 140, 141, 141]
```

2026-11-12 135 → 2026-12-19 141（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0ad1184a925c` · [字段定义](../../DATASET.md)*
