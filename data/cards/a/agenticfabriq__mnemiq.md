# agenticfabriq/mnemiq

⭐ 88 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/agenticfabriq/mnemiq) · [官网](https://www.agenticfabriq.com/mnemiq) · 组织维护

**可在自己数据库上调优与评测的 text-to-SQL 引擎**

开源 text-to-SQL 引擎：模型生成候选 SQL 后，由确定性层裁决——只读、权限内对象、源方言编译、EXPLAIN 通过，任一不满足即拒绝并说明原因。管道各阶段（模型选择、schema 检索、语义富集、验证器阈值、行列策略）以命名配置文件暴露为可调设置，mnemiq sweep 可在自己的问题集上自动寻找各模型的配置。内置评测框架按返回数据而非 SQL 字符串判分，区分答对/拒绝/答错三个数字；打分器独立于引擎仓库 beacon。通过 uv 安装，数据不出自建环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型仅提议 SQL，确定性 decider 强制只读、权限与 EXPLAIN 校验后才执行
- 管道九阶段全部为可读可改的设置，支持命名 profiles 与 sweep 自动调优
- 三级语义层：表结构/主外键与画像/LLM 提议且可人工认证的定义与词表
- 评测按返回数据判分，答对/拒绝/答错分列；基准跑 BIRD、Spider 系列

## 适用场景

- 在自己的数据仓库上回答自然语言数据问题
- 评测不同 text-to-SQL 配置在自己 schema 上的表现
- 按角色/行列策略控制哪些表列可被查询
- 通过本地 OpenAI 兼容端点让数据不离开内网

## 场景标签

`数据分析` `模型评测` · 领域:效率与自动化

## 证据(README 行号)

> L7: An open-source engine that answers natural-language questions over your database, built so that
> L39: mnemiq is built to make both halves answerable. It is Apache-2.0, runs inside your own environment
> L46: mnemiq separates writing SQL from deciding to run it. A model proposes a query. A deterministic

## 星数曲线

```mermaid
xychart-beta
    title "agenticfabriq/mnemiq 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-22", "2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 81 --> 89
    line [82, 83, 82, 83, 84, 85, 86, 87, 88, 88]
```

2026-12-03 82 → 2027-01-01 88（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `416edd96330a` · [字段定义](../../DATASET.md)*
