# Vedantgitbot/booth

⭐ 44 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Vedantgitbot/booth) · [官网](https://pypi.org/project/boothpy/) · 个人维护

**给 LLM 应用加输出校验检查点的零依赖 Python 库**

BOOTH 在 LLM 响应与应用下一步动作之间插入检查点，返回结构化 BoothResult，让应用据此决定继续、拒绝或处理不确定。三个 API：同步 check()（解析/歧义/置信度/自定义校验，带重试）、异步 acheck()、check_with_evidence()（用自备比较器核验答案与证据，不调用 LLM）。零依赖、provider 无关，模型调用函数由应用提供。提供同步/异步、证据核验与多个 provider 示例。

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

- 三种检查点 API：check()、acheck()、check_with_evidence()，返回含状态码与诊断字段的 BoothResult
- ACCEPTED/REPAIRED/AMBIGUOUS/UNCERTAIN/BLOCKED 状态码，置信度阈值默认 0.7
- 零依赖且 provider 无关，应用自带模型调用函数
- 附带 Groq、Ollama、Gemini、Anthropic、Hugging Face 等可运行示例并记录实测结果

## 适用场景

- 在 LLM 应用里拦截低置信、含歧义或解析失败的模型输出
- 用证据比较器校验 RAG 回答是否与文档一致
- 数学/多步推理任务用 REASONING_SUFFIX 给模型留推理空间

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L37: BOOTH adds a checkpoint between an LLM response and your application's next action. It returns a structured `BoothR
> L199: BOOTH has zero dependencies and is provider-agnostic. Your application supplies the model-calling function, so BOO

## 星数曲线

```mermaid
xychart-beta
    title "Vedantgitbot/booth 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-14", "2026-12-15", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 33 --> 44
    line [34, 36, 34, 35, 36, 35, 36, 38, 40, 41, 42, 43, 43]
```

2026-12-04 34 → 2027-01-02 43（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `9b5b436d29a4` · [字段定义](../../DATASET.md)*
