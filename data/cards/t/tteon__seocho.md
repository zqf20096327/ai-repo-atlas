# tteon/seocho

⭐ 59 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/tteon/seocho) · [官网](https://seocho.blog/) · 个人维护

**为 agent 提供经审核事实与本体对齐的图记忆中间件**

SEOCHO 是一个独立 Python SDK（alpha 阶段，MIT 许可），用于让多个 agent 共享经核验的事实与定义：用户定义关系、审批人和证据来源，agent 回答前可检查图是否同步到最新修订，并能重建早期修订支持的答案。提供内存态离线示例、CLI 工具、HTTP 运行时与可复现的索引/查询实验；基线运行时为 DozerDB 与 OpenAI Agents SDK，实时运行需配置 provider 与图数据库，可能产生 provider 费用。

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

- 基于修订与证据的图记忆：graph 落后时应用可拒绝回答（withheld）
- 可重建某次修订时被支持的答案（previously-known）
- 支持 NVIDIA Auto Ontology 集成与 MCP server 上提供审核过的报告（均为可选）
- CLI 支持文档项目索引与离线 dry-run 检查

## 适用场景

- 多个 agent 需要基于同一份经审核知识一致作答
- 知识更正后拦截仍基于旧图数据的回答
- 复用经过审核的 SQL 报告定义
- 对比不同索引或模型变更的评测结果

## 场景标签

`知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Graph memory for agents that share verified facts and definitions.**
> L15: SEOCHO is a standalone Python SDK. You define the relationships that matter
> L186: SEOCHO is **alpha**. DozerDB and the OpenAI Agents SDK are the baseline

## 星数曲线

```mermaid
xychart-beta
    title "tteon/seocho 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-10", "2026-12-22"]
    y-axis "stars" 58 --> 61
    line [60, 59, 59]
```

2026-11-23 60 → 2026-12-22 59（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `56bf98f42957` · [字段定义](../../DATASET.md)*
