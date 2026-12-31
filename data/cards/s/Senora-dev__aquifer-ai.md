# Senora-dev/aquifer-ai

⭐ 15 · Python · NOASSERTION · 推送 2026-11-13 · [GitHub](https://github.com/Senora-dev/aquifer-ai) · [官网](https://aquifer-ai.dev) · 组织维护

**给 AI 编码代理提供带出处的工程上下文的自托管 MCP 检索层**

自托管的检索层，通过 MCP 向编码代理暴露 5 个只读工具（语义搜索、实体关系、原文取回等），从 GitHub 仓库提取实体与依赖关系并附证据（仓库、路径、commit、行号）。确定性解析器产出 explicit_reference 事实，用户自己的 Bedrock LLM 从文档散文中抽取关系并标注为声明。可部署在用户 AWS 账户（约 $20/月小配置或 CDK 规模配置），也可完全本地运行（词汇嵌入、无 LLM）。单信任域，无按用户权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 提供 5 个只读工具，每条结果附仓库/路径/commit/行号证据
- 确定性解析 Terraform、docker-compose、Backstage 描述符，带精确行号
- LLM 抽取的关系标注来源状态（claimed/removed/proposed 等），引用逐字核对
- 数据全部留在用户基础设施，无运营后端与遥测

## 适用场景

- 让编码代理改动系统前查询真实依赖关系及出处
- 基于 GitHub README、issue、PR 建立带溯源的工程知识索引
- 本地无 AWS 演示代理上下文检索流程

## 场景标签

`语义搜索` `知识图谱` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L7: Aquifer is a self-hosted, **source-available** retrieval layer that coding agents query over the
> L8: **Model Context Protocol (MCP)**. It ingests engineering sources (GitHub today), extracts the
> L54: Details: docs/concepts.md. Connecting Claude Code, Cursor or another MCP

## 星数曲线

```mermaid
xychart-beta
    title "Senora-dev/aquifer-ai 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-02 15 → 2026-12-31 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `61d5216d398e` · [字段定义](../../DATASET.md)*
