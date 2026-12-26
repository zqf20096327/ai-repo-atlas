# GetCassis/ontology-skills

⭐ 39 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/GetCassis/ontology-skills) · [官网](https://blog.getcassis.com/a-blank-beats-a-guess/) · 组织维护

**为分析型 agent 构建与扩展本体定义的技能包**

Cassis 提供 ontology-bootstrap 与 ontology-expansion 两个编码 agent 技能：读取 schema 导出、dbt 项目、仪表盘导出、语义层模型与文档等既有数据资产，生成可像代码一样评审的本体文件树（域、指标、过滤器），每条声明标注来源，无证据支持的列留空并归入待答问题。运行经四个检查点由用户裁决业务含义，变更可经 Git 评审。提供 npx 安装与手动 Python 脚本路径，本地运行、无遥测，模型调用费用随运行规模变化。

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

- 从 schema/dbt/仪表盘/语义层生成证据可溯的本体文件树
- 无证据支持的定义留空并生成 blocking questions 而非猜测
- 四个人工检查点决定业务含义，输出可经 Git 评审
- judge 阶段重读每条草拟声明与其来源比对

## 适用场景

- 为分析 agent 生成数据仓库的首个语义本体
- 增量扩展团队已维护的指标与域定义
- 发现文档与 SQL 不一致、无人佐证的指标等流水线缺陷
- 把结果合并回既有 dbt 项目

## 场景标签

`数据分析` `知识图谱` · 领域:效率与自动化

## 证据(README 行号)

> L3: Skills for building and expanding the context an analytics agent needs. Both start from
> L68:    npx skills add GetCassis/ontology-skills --skill ontology-bootstrap --full-depth
> L79: 3. Open your coding agent in a folder next to them and ask:

## 星数曲线

```mermaid
xychart-beta
    title "GetCassis/ontology-skills 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-03", "2026-12-07", "2026-12-16", "2026-12-18", "2026-12-25", "2026-12-26"]
    y-axis "stars" 31 --> 40
    line [32, 33, 34, 35, 36, 38, 39, 39]
```

2026-11-27 32 → 2026-12-26 39（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 low · 依据 README sha `5e2ad789c9eb` · [字段定义](../../DATASET.md)*
