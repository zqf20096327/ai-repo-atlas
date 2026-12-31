# HiveForensics-AI/knolo-core

⭐ 1,432 · JavaScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/HiveForensics-AI/knolo-core) · [官网](https://knolo.org) · 组织维护

**给 AI agent 提供可移植可验证知识共享的开源框架**

Knolo 让多个 AI agent 之间共享知识：将知识库打包为自包含的 Knowledge Image，按 digest 固定，通过 MCP 在本地挂载，并以 receipt/state root 证明检索使用了哪些证据。核心机制包括 V5 容器（双超级块、不可变段、SHA-256 根）、KAR 最小证据集检索、确定性查询计划与 V4 迁移路径。限制：本体不调用模型、不运行 agent，推理由宿主负责；验证通过只表示证据要求满足，不等于结论为真。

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

- Knowledge Image 可移植知识容器，按 digest 固定并可经 MCP 本地挂载
- KAR 确定性检索最小证据集，评估可重放并输出 receipt
- 提供 LangChain/LlamaIndex/Python 集成与 create-knolo-app 脚手架
- 本地优先、确定性、无需向量数据库

## 适用场景

- 让多个 agent 共享并核验同一份知识库
- 需要可审计、可重放检索结果的 RAG 基础设施
- 将知识资产从单一应用中迁移出来跨运行时使用

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L5: Knolo is the open framework AI agents use to share knowledge with one
> L13: agent checks the mounted image against its pin. Knolo does not call a
> L135: The boundary is intentional. Knolo owns the artifact, identity, evidence, roots, validation, deterministic plannin

## 星数曲线

```mermaid
xychart-beta
    title "HiveForensics-AI/knolo-core 星数(近 24 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 39 --> 1558
    line [165, 170, 176, 186, 187, 193, 199, 204, 203, 213, 218, 224, 252, 378, 701, 1167, 1346, 1375, 1402, 1414, 1419, 1424, 1432, 1432]
```

2026-12-02 165 → 2026-12-31 1,432（+1,267）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `228ba85e51ad` · [字段定义](../../DATASET.md)*
