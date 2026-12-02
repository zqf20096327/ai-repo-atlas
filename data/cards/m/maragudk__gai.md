# maragudk/gai

⭐ 55 · Go · MIT · 推送 2026-11-25 · [GitHub](https://github.com/maragudk/gai) · [官网](https://gai.maragu.dev) · 组织维护

**帮助 Go 开发者接入和使用 LLM 与其他 AI 模型的库**

一个正在开发中的 Go 语言库，为使用基础模型、大语言模型及其他 AI 模型提供统一接口。提供 OpenAI、Google、Anthropic 三家客户端实现，支持工具调用（含自定义工具），并内置 Evals 评测机制：通过 go test 运行评测，用词法相似度与语义相似度评分器对模型输出打分，支持多模态评测。README 中的术语表将 GAI 概念映射到三家供应商 SDK 的对应类型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 提供 OpenAI、Google、Anthropic 三家客户端实现
- 支持工具调用（Tools 与自定义 Tools）并附示例
- 内置 Evals 评测框架，含词法/语义相似度评分器与多模态评测
- 提供 GAI 概念到各家供应商 SDK 的术语映射表

## 适用场景

- 在 Go 项目中统一接入多家 LLM 供应商
- 为模型输出构建自动化评测（evals）并输出 jsonl 结果
- 实现带工具调用的 LLM 应用

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L8: Go Artificial Intelligence (GAI) helps you work with foundational models, large language models, and other AI models
> L26: These client implementations are available:

## 星数曲线

```mermaid
xychart-beta
    title "maragudk/gai 星数(近 3 点)"
    x-axis ["2026-10-30", "2026-11-08", "2026-12-02"]
    y-axis "stars" 53 --> 56
    line [54, 55, 55]
```

2026-10-30 54 → 2026-12-02 55（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `46bf281821bb` · [字段定义](../../DATASET.md)*
