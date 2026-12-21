# tenwritehq/trimwise

⭐ 11 · Python · MIT · 推送 2026-10-22 · [GitHub](https://github.com/tenwritehq/trimwise) · [官网](https://aatbit.com/opensource/trimwise/) · 组织维护

**给 LLM prompt 做查询感知压缩的 Python 库**

Trimwise 从长文本中按 token/词/字符预算抽取与查询相关的片段，保留原文措辞与顺序，并给出每段在原文中的位置；多来源可共享一个预算。默认 auto 策略基于词法匹配（lexical/structural），不下载模型；semantic/hybrid 需自备 embedding 回调或可选语义模型。支持 LangChain/LlamaIndex 集成、OpenTelemetry 观测，并提供免费公共 API。MIT 许可，由 AATBIT Labs 维护。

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

- 查询感知的片段抽取，保留原文措辞、顺序与位置索引
- token/词/字符三种预算单位，多来源共享限额
- 默认策略不下载模型，semantic/hybrid 需 embedding 回调
- OpenTelemetry spans 与免费公共 API

## 适用场景

- 长报告超出模型上下文预算时抽取相关片段
- 多个文档来源共享一个 prompt 预算
- 在使用 LangChain/LlamaIndex 的应用中压缩上下文

## 场景标签

`提示工程` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L6: Need to fit a long document into a small AI prompt budget? Trimwise picks excerpts from
> L13: Using a retrieval framework? See the LangChain
> L78: Start with the default, `auto`. With a question, it matches relevant words (`lexical`).

## 星数曲线

```mermaid
xychart-beta
    title "tenwritehq/trimwise 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-14", "2026-12-21"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-05 10 → 2026-12-21 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `b1748c97557b` · [字段定义](../../DATASET.md)*
