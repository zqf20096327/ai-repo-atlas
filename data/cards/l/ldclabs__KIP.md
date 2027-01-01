# ldclabs/KIP

⭐ 93 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ldclabs/KIP) · [官网](https://anda.ai) · 组织维护 · 中文 README

**AI agent 持久记忆与学习协议：可携带、可审计的认知状态**

KIP 是面向 AI agent 记忆与学习的开放协议（当前默认版本 2.0 为规范性草案，v1.0-RC11 冻结供迁移）。协议将命题与断言分离、在读取时经认识投影计算信念，保留时间性、证据与溯源，提供 Watch/action_gate 等主动性机制与基于 Outcome Evidence 的技能生命周期（proposed→trialed→adopted→revoked）。配套提供 MCP server（@ldclabs/kip-mcp）、TypeScript 工具包（@ldclabs/kip-lang）、VS Code 扩展与 Anda Brain 记忆服务，供 agent 集成与协议实现者使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 命题/断言/信念三层分离，读取时经 Epistemic Projection 计算信念
- 三类变更保留三种历史，不重写过去，历史查询可答
- Watch/action_gate/LIST DEPENDENTS/PURGE PAYLOAD 四项主动性机制
- 引擎一致性覆盖 32 个 fixture 共 505 个用例

## 适用场景

- 为 agent 接入可携带、可审计的持久记忆（MCP server）
- 实现 KIP 协议的引擎并运行一致性检查
- 通过 Outcome Evidence 反馈让 agent 技能经试用后采用

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L21: - **Agent integration:** Memory Interface, the Agent memory card, the native KIP 2.0 MCP server (`@ldclabs/kip-mcp`
> L24: - **Developer tools:** TypeScript language toolkit (`@ldclabs/kip-lang`), MCP server (`@ldclabs/kip-mcp`), and VS C
> L88: KIP does not define an admission threshold, an interruption policy, a salience algorithm, a consolidation schedule,

## 星数曲线

```mermaid
xychart-beta
    title "ldclabs/KIP 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-15", "2027-01-01"]
    y-axis "stars" 91 --> 94
    line [92, 93, 93]
```

2026-12-02 92 → 2027-01-01 93（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0bfec8147d72` · [字段定义](../../DATASET.md)*
