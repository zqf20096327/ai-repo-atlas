# tteon/seocho

⭐ 59 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/tteon/seocho) · [官网](https://seocho.blog/) · 个人维护

**为多 agent 提供带证据校验的图谱记忆中间件 SDK**

SEOCHO 是独立的 Python SDK 与运行时，用于 agent 共享经过验证的事实与定义：开发者定义关系模式、审批人与证据来源，agent 回答前检查图谱是否同步到所需版本，并可将答案回溯到早期修订的支持状态。提供内存态离线示例（无需 API key 或数据库）、Ontology 模块组合命令、CLI 与 HTTP runtime；生产路径需配置 provider 与 DozerDB 或 Neo4j 图数据库。状态为 Alpha，PyPI 0.6.0 wheel 早于 agent memory API。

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

- agent 回答前校验图谱修订进度，落后时 withholding 答案
- Ontology 模块组合（含 sosa/qudt 制造业 profile）与 schema 检查 CLI
- 离线示例用内存态 journal/graph，零模型调用复现
- 支持 NVIDIA Auto Ontology 导入审计与 Text2Cypher 本地生成

## 适用场景

- 多个 agent 共享知识图谱时保证答案与最新修订一致
- 按审批状态复用经审核的 SQL 报告
- 将文档索引为图谱并附带证据溯源

## 场景标签

`Agent 记忆` `多智能体` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L15: SEOCHO is a standalone Python SDK. You define the relationships that matter
> L17: A second agent can check whether its graph has caught up before answering.
> L205: |Embed the engine in an agent|Local Python SDK|Ontology, database, model and workspace|

## 星数曲线

```mermaid
xychart-beta
    title "tteon/seocho 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-10", "2026-12-25"]
    y-axis "stars" 58 --> 61
    line [60, 59, 59]
```

2026-11-26 60 → 2026-12-25 59（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `9fd7f254286e` · [字段定义](../../DATASET.md)*
