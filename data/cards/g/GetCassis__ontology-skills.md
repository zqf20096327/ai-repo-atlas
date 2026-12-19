# GetCassis/ontology-skills

⭐ 38 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/GetCassis/ontology-skills) · [官网](https://blog.getcassis.com/a-blank-beats-a-guess/) · 组织维护

**为分析型 agent 构建和扩展数据本体（ontology）的技能集**

提供两个编码代理技能：ontology-bootstrap 从既有数据资产（schema 导出、dbt 项目、仪表盘导出、语义层）构建初始本体，ontology-expansion 扩展已维护的本体。运行过程以证据为核心：列描述优先沿用用户自己的文档，无法证实则留空并生成问题；每条声明标注来源并有 judge 复核环节。输出为可像代码一样评审的文件树，运行在四个 checkpoint 处暂停交由用户裁决商业含义。在 GitLab 公开分析项目上覆盖 97.4% 列。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ontology-bootstrap / ontology-expansion 两个技能从 schema、dbt、仪表盘、语义层构建与扩展本体
- 每条声明标注来源并经 judge 复核，无证据的定义留空并生成问题
- 四个人工 checkpoint：范围、域树、指标佐证、阻塞性问题
- 本地运行，无账号、无 key、无遥测；可 --emit dbt 合并回 dbt 项目

## 适用场景

- 为分析 agent 生成带证据的数据本体与指标定义
- 给现有 dbt 项目批量补齐列文档并暴露矛盾点
- 把 Power BI/Cube/LookML 等语义层指标纳入统一本体
- 分批（每次 20-30 表）渐进扩展仓库的语义层

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L3: Skills for building and expanding the context an analytics agent needs. Both start from
> L68:    npx skills add GetCassis/ontology-skills --skill ontology-bootstrap --full-depth
> L140: The skill drives these steps for you. To drive them yourself, clone this repository and install

## 星数曲线

```mermaid
xychart-beta
    title "GetCassis/ontology-skills 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-29", "2026-12-03", "2026-12-07", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 31 --> 39
    line [32, 33, 34, 35, 36, 38, 38]
```

2026-11-20 32 → 2026-12-19 38（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `280eff68738b` · [字段定义](../../DATASET.md)*
