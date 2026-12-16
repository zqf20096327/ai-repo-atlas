# SolidLao/GenDB

⭐ 75 · C++ · Apache-2.0 · 推送 2026-11-03 · [GitHub](https://github.com/SolidLao/GenDB) · [官网](https://genlang-v.github.io/GenDB-V/) · 个人维护

**面向开发者的 LLM 生成式查询引擎，为数据与硬件定制执行代码**

GenDB 以数据库 schema、SQL 查询、数据文件、硬件规格与用户配置为输入，由五个 LLM agent（负载分析、存储/索引设计、查询规划、代码生成、查询优化器）通过结构化 JSON 协作，输出定制化的存储结构、索引与每查询独立可执行文件。支持 Claude 与 OpenAI Codex 两种 agent 提供方，SQL 模板级生成与组件复用，带实验性自进化记忆系统；在 TPC-H 与 SEC-EDGAR 上做了基准评测。项目已声明停止维护，继任者为 GenDB-V。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个 LLM agent 流水线：负载分析→存储设计→规划→生成→优化
- SQL 模板级代码生成，同模板查询复用已生成代码并按硬件指纹自动重测
- 多模型骨干（Opus 4.6、GPT-5.4、GPT-5.3-Codex）与多 agent 提供方（Claude/Codex SDK）
- 实验性自进化记忆系统（--memory-dir，默认关闭）

## 适用场景

- 对重复执行的 OLAP 负载生成定制化查询执行代码
- 将 GenDB 与传统 DBMS 组成混合架构加速高频查询
- 通过交互式 Demo 探索生成流水线并自建查询测试

## 场景标签

`多智能体` `代码生成` `数据分析` · 领域:Agent 开发

## 证据(README 行号)

> L18: **Input:** database schema, SQL queries, data files, hardware specs, and user configurations (optimization targets,
> L51: GenDB supports multiple LLM agent providers — currently **Claude** (via `@anthropic-ai/claude-agent-sdk`) and **Ope

## 星数曲线

```mermaid
xychart-beta
    title "SolidLao/GenDB 星数(近 4 点)"
    x-axis ["2026-11-17", "2026-11-28", "2026-12-13", "2026-12-16"]
    y-axis "stars" 73 --> 76
    line [75, 74, 75, 75]
```

2026-11-17 75 → 2026-12-16 75（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `389a75167b6f` · [字段定义](../../DATASET.md)*
