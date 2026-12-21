# prachh/ontoforge

⭐ 3 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/prachh/ontoforge) · [官网](https://prachh.github.io/ontoforge/) · 个人维护

**把代码库转为业务本体与知识图谱的本地分析工具**

读取源代码（静态分析，不执行代码），抽取领域概念、业务规则、生命周期与代码映射，构建本体与代码知识图谱，支持 2D/3D/VR 浏览与基于数据出处的 AI 问答。核心机制包括多语言静态解析器、内置 OWL 2 RL 推理器、生成式本体（含预算上限与 AI judge 回滚错误声明）。本地优先、无遥测，定位为本地单用户应用，无认证，需绑定 localhost 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 静态解析 Python/Java/TS/SQL 等多语言生成业务本体，无需 AI 也可运行
- 内置 OWL 2 RL 推理器，输出分类、矛盾与推导事实并附解释
- 生成式本体带成本预算、缓存与 AI judge 校验回滚
- OWL/Turtle、Neo4j、GraphML 等多种开放格式输出

## 适用场景

- 新成员入职时了解遗留系统的业务规则
- 与领域专家一起评审从代码中提取的业务规则
- 修改前评估某个概念在代码与领域中的影响范围
- 为 AI agent 提供准确的领域上下文

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L31: - **Code to ontology without AI**: static parsers for Python, Java, JavaScript, TypeScript, Vue, SQL, OpenAPI, Mave
> L39: - **Grounded chat**: ask about a source in plain language. Answers come only from that source's data, cite concepts
> L41: - **Private by design**: runs on your machine, never executes analysed code, no telemetry, any AI provider (Ollama,

## 星数曲线

```mermaid
xychart-beta
    title "prachh/ontoforge 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7b7033ea3966` · [字段定义](../../DATASET.md)*
