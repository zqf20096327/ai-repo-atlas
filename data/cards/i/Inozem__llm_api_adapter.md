# Inozem/llm_api_adapter

⭐ 27 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Inozem/llm_api_adapter) · [官网](https://llm-api-adapter.dev/) · 个人维护

**面向开发者的多 LLM 提供商统一 Python SDK**

轻量、带类型的 provider-neutral Python SDK，通过统一 chat 接口直接调用各提供商 API，唯一必需运行时依赖为 requests。支持同步与异步请求、流式输出、工具调用、结构化输出、图像与 PDF 输入，并规范化 usage 与错误信息；核心内置 OpenAI、Anthropic、Google Gemini，其他提供商以可选包形式提供，提供模型目录查询能力与用量/成本跟踪。另有关联项目 llm-api-resilience 提供重试与故障转移。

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

- 统一接口直接调用提供商 API，必需依赖仅 requests
- 支持同步/异步、流式、工具调用、结构化输出、图像与 PDF 输入
- 规范化 usage 与错误，含用量与成本跟踪
- 核心之外提供商以可选 extras 包提供

## 适用场景

- 在多个 LLM 提供商之间用同一套代码切换调用
- 为应用接入工具调用与结构化输出
- 跟踪不同提供商调用的用量与成本

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: LLM API Adapter is a lightweight, typed, provider-neutral Python SDK that calls provider APIs directly through a con
> L35: Core includes OpenAI, Anthropic and Google Gemini. Other integrations are optional packages. The provider index lin

## 星数曲线

```mermaid
xychart-beta
    title "Inozem/llm_api_adapter 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-30", "2026-12-31"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-12-23 26 → 2026-12-31 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `b93b9247b129` · [字段定义](../../DATASET.md)*
