# Vedantgitbot/booth

⭐ 38 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Vedantgitbot/booth) · [官网](https://pypi.org/project/boothpy/) · 个人维护

**给 LLM 应用加输出校验检查点的零依赖 Python 库**

BOOTH 是一个零依赖的 Python 检查点层，插在 LLM 响应与应用下一步动作之间：对模型输出做解析、歧义、置信度与自定义校验，返回结构化 BoothResult（ACCEPTED/REPAIRED/AMBIGUOUS/UNCERTAIN/BLOCKED），默认置信度阈值 0.7，支持同步、异步与基于证据比较的检查三种 API。应用自带模型调用函数，BOOTH 本身不绑定任何客户端。通过 pip 安装，MIT 许可，附多提供商可运行示例与基准记录。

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

- 三种 API：check()/acheck()/check_with_evidence()，返回结构化 BoothResult
- 五种状态码（含 REPAIRED 重试通过）与诊断字段（method/detail/call_failed/attempts）
- 证据比对由调用方提供 comparator（示例含关键词匹配与 NLI 模型）
- 零依赖、provider-agnostic，模型调用函数由应用自行提供

## 适用场景

- 在 LLM 应用中拦截低置信、歧义或解析失败的回答
- 对答案与政策/检索文档做证据一致性校验并阻止矛盾回答
- RAG 流水线中为模型输出加一道可调校验层

## 场景标签

 · 领域:LLM 基础设施/可靠性

## 证据(README 行号)

> L36: BOOTH adds a checkpoint between an LLM response and your application's next action. It returns a structured `BoothR
> L163: |`booth.check()`|Synchronous|Evaluates model responses for parsing, ambiguity, confidence, and an optional custom 
> L228: BOOTH has zero dependencies and is provider-agnostic. Your application supplies the model-calling function, so BOO

## 星数曲线

```mermaid
xychart-beta
    title "Vedantgitbot/booth 星数(近 14 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-14", "2026-12-15", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 30 --> 39
    line [31, 32, 33, 34, 33, 34, 36, 34, 35, 36, 35, 36, 38, 38]
```

2026-11-25 31 → 2026-12-24 38（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `839572e1cdb8` · [字段定义](../../DATASET.md)*
