# jmmana/AskYourData

⭐ 8 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/jmmana/AskYourData) · 个人维护

**让业务人员用自然语言查询数据库的 AI 聊天（NL2SQL）**

AskYourData 是一个面向数据库自然语言问答的 AI 聊天应用：用户提问后，系统先请求缺失信息（如时间范围），再由 AI 模型产出结构化计划，由确定性引擎生成 SQL，所有 SQL 经 sqlglot 语法树校验（仅 SELECT、白名单、角色过滤、LIMIT）后执行。支持语义模型定义、指标目录、中文/西英日期解析、结果卡片与图表、API/嵌入式聊天集成。技术栈为 FastAPI + React，Docker 单容器部署。项目 v0.1.0 已发布，处于活跃开发中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- SQL 守护层：仅 SELECT、语法树校验、表列白名单与角色过滤注入
- 提问前先澄清缺失信息，展示推理过程
- 多数据库支持：PostgreSQL、SQL Server、Oracle、BigQuery 等经 SQLAlchemy
- 多种 AI 提供商：API 直连、云平台、中国模型与本地 Ollama/vLLM

## 适用场景

- 让不懂 SQL 的经理直接用自然语言查询销售数据
- 在企业内网部署，数据不出本地（Ollama 本地模型）
- 将 NL2SQL 聊天嵌入自有产品（API key 或嵌入式组件）

## 场景标签

`数据分析` `聊天机器人` · 领域:效率与自动化

## 证据(README 行号)

> L5: AskYourData es un chat de IA que **razona tu pregunta, te pide lo que falta y escribe SQL seguro** sobre tu base de 
> L32: 2. **La IA propone, el motor dispone.** El modelo de IA entiende la intención y devuelve un plan estructurado. Las 
> L55: **🛡️ SQL seguro por diseño**

## 星数曲线

```mermaid
xychart-beta
    title "jmmana/AskYourData 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 7 --> 9
    line [8, 8]
```

2026-12-10 8 → 2026-12-12 8（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `b83aa56a72c5` · [字段定义](../../DATASET.md)*
