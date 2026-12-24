# Inozem/llm_api_adapter

⭐ 26 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Inozem/llm_api_adapter) · [官网](https://llm-api-adapter.dev/) · 个人维护

**统一调用 10+ LLM 提供商 API 的轻量 Python SDK**

直接调用各提供商 API 的统一聊天接口 SDK，唯一必需运行时依赖为 requests；支持同步/异步、流式、工具调用、结构化输出、图像与 PDF 输入、用量与成本的归一化统计。核心内置 OpenAI/Anthropic/Gemini，其余提供商为可选集成包；提供 openai_compatible 与 anthropropic_compatible 自定义端点接入。需 Python 3.10+，MIT 许可；Vertec 产品将其捆绑用于自定义 Python 扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直接调用提供商 API，唯一必需运行时依赖为 requests
- 支持同步/异步、流式、工具调用、结构化输出与用量/成本跟踪
- openai_compatible / anthropropic_compatible 自定义端点接入
- 核心内置三家提供商，其余为可选集成包

## 适用场景

- 用统一接口在多个 LLM 提供商之间调用
- 统计应用的 token 用量与成本估算
- 接入 OpenAI 兼容或 Anthropic 兼容的自建端点

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: LLM API Adapter is a lightweight, typed, provider-neutral Python SDK that calls provider APIs directly through a con
> L35: Core includes OpenAI, Anthropic and Google Gemini. Other integrations are optional packages. The provider index lin

## 星数曲线

```mermaid
xychart-beta
    title "Inozem/llm_api_adapter 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-12-23 26 → 2026-12-24 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `b1d5446c1b14` · [字段定义](../../DATASET.md)*
