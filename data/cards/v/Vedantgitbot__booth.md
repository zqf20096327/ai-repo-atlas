# Vedantgitbot/booth

⭐ 43 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Vedantgitbot/booth) · [官网](https://pypi.org/project/boothpy/) · 个人维护

**面向 LLM 开发者的输出校验检查点库**

零依赖的 Python 库，在模型响应与应用下一步动作之间插入检查点：解析输出、检测歧义、按置信度阈值（默认 0.7）判定，并提供 check_with_evidence() 用用户指定的比较函数对照证据评估答案。返回结构化 BoothResult，含 ACCEPTED/REPAIRED/AMBIGUOUS/UNCERTAIN/BLOCKED 五种状态码、重试机制与诊断字段。模型调用由应用自己负责，BOOTH 本身不访问任何 provider；MIT 许可，经 PyPI 分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- check()/check_with_evidence()/acheck() 三个 API，同步与异步
- 五种状态码（ACCEPTED/REPAIRED/AMBIGUOUS/UNCERTAIN/BLOCKED）的结构化 BoothResult
- check_with_evidence() 本身不调用 LLM，比较函数由用户提供
- 零依赖、provider 无关：应用自行提供模型调用函数

## 适用场景

- 拦截幻觉/编造的回答，如文档问答中与政策矛盾
- 对结构化 JSON 输出做解析与置信度把关
- 本地小模型部署时做证据一致性校验
- RAG 管道中对最终答案与检索证据的一致性检查

## 场景标签

 · 领域:LLM 基础设施/可靠性

## 证据(README 行号)

> L37: BOOTH adds a checkpoint between an LLM response and your application's next action. It returns a structured `BoothR
> L164: |`booth.check()`|Synchronous|Evaluates model responses for parsing, ambiguity, confidence, and an optional custom 
> L229: BOOTH has zero dependencies and is provider-agnostic. Your application supplies the model-calling function, so BOO

## 星数曲线

```mermaid
xychart-beta
    title "Vedantgitbot/booth 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-14", "2026-12-15", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2027-01-01"]
    y-axis "stars" 32 --> 44
    line [33, 34, 36, 34, 35, 36, 35, 36, 38, 40, 41, 42, 43]
```

2026-12-03 33 → 2027-01-01 43（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `abc17205c525` · [字段定义](../../DATASET.md)*
