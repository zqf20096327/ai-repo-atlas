# Lightning-Learning-Studios/yochai-kg

⭐ 17 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Lightning-Learning-Studios/yochai-kg) · [官网](https://yochai.lightningstudios.ai/open-kg) · 组织维护

**面向 AI agent 的犹太典籍知识图谱只读 MCP 网关**

以只读 MCP 网关形式开放一个犹太文本传统知识图谱：1,037 部典籍、37.3 万双语语义段落（按意义检索）、257 万实体、1.7 万概念及先修学习 DAG。提供 24 个策展工具加 run_cypher 只读遍历，所有结果附引用与原文深链；图谱运行于自托管 Neo4j 5。两条接入路径：Claude/ChatGPT 插件（面向普通使用者）与需免费 API key 的开发者网关；/skills 目录提供 dvar torah、source sheet 等 SKILL.md 配方。声明图谱不可写入，产出为学习材料而非律法裁决。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 25 个只读 MCP 工具，含 run_cypher 自由遍历与完整 schema 文档
- 37.3 万双语段落按语义单元嵌入，支持意义检索
- 概念层含先修 DAG、269 星座/11 星系主题地图与时序关系
- /skills 提供可复用输出配方（讲章、来源表、引用核验、大纲）

## 适用场景

- 让 agent 帮我找犹太典籍中某个主题的真实出处并核对引用
- 按先修顺序规划一门犹太概念课的教学序列
- 在 Talmud 页面上梳理论辩结构与相关概念关系
- 在图谱数据集上做概念网络与实体关系的量化研究

## 场景标签

`知识图谱` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L3: **A read-only doorway into a knowledge graph of the Jewish textual tradition — open to any AI agent.**
> L5: This repository is a gateway. Behind it sits a graph that weaves together more than a thousand foundational Jewish w
> L39: |**The developer gateway** (below)|Builders and researchers|A free key|Every graph tool, plus `run_cypher` for free

## 星数曲线

```mermaid
xychart-beta
    title "Lightning-Learning-Studios/yochai-kg 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-01 17 → 2026-12-31 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 low · 依据 README sha `82cd578eeed3` · [字段定义](../../DATASET.md)*
