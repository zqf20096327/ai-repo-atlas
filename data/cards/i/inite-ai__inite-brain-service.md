# inite-ai/inite-brain-service

⭐ 45 · TypeScript · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/inite-ai/inite-brain-service) · [官网](https://brain.inite.ai) · 组织维护

**为 AI agent 提供长期记忆的双时态知识图谱服务**

以 REST 与 MCP 为接口的记忆服务：用双时态知识图谱（valid time + knowledge time）存储结构化事实、来源片段（episodes）、场景与信念，支持混合检索、图检索与多跳检索，合成答案附带事实指针并可在证据不足时拒答；冲突写入会被取代或标记为 COMPETING 而非静默覆盖。多租户隔离、按读写划分的 API key、PII 控制与 GDPR forget_entity（留墓碑）。提供 Docker 快速启动、源码运行与托管服务，附 6 个行业 Domain Pack 与内置代码记忆包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双时态事实存储，冲突写入被取代或标记 COMPETING，不静默覆盖
- 答案合成附带事实引用，严格模式证据不足时拒答
- GDPR forget_entity 遗忘并保留墓碑，多租户独立数据库与分级 API key
- Domain Pack 机制：6 个行业包 + 内置 code_memory 包，可自建并发布到 registry

## 适用场景

- 为跨会话的 AI agent 提供带出处的长期记忆
- 需要审计记忆变更历史与来源的知识管理系统
- 需满足 GDPR 遗忘要求的多租户 agent 记忆后端
- 沉淀工程决策与代码演进原因的团队代码记忆

## 场景标签

`Agent 记忆` `知识图谱` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Open-source memory for AI agents: a bitemporal knowledge graph with provenance, over MCP and REST.
> L45: or point an MCP client at `http://localhost:3030/mcp` with
> L149: **Separate serving and background work.** The NestJS service uses a

## 星数曲线

```mermaid
xychart-beta
    title "inite-ai/inite-brain-service 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 41 --> 46
    line [42, 43, 44, 45, 45]
```

2026-11-07 42 → 2026-12-07 45（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `1905083d0e65` · [字段定义](../../DATASET.md)*
