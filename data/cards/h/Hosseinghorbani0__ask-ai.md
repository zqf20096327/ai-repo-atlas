# Hosseinghorbani0/ask-ai

⭐ 16 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Hosseinghorbani0/ask-ai) · 个人维护

**统一的 Python LLM SDK：多厂商接入、流式与结构化校验**

类型化的 Python SDK，为 OpenAI、Anthropic、Gemini、Groq、Azure OpenAI、OpenRouter 及 OpenAI 兼容端点提供统一客户端接口，支持流式输出、dataclass/Pydantic 结构化校验、重试与多厂商 fallback 共享尝试上限和总超时。核心包无必需依赖，按 extras 安装各厂商 SDK。面向需要在多个 LLM 提供商之间切换、但不改流式与校验代码的 Python 开发者。不含工具执行、视觉输入与跨进程对话历史。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 统一 client.ask / 流式 / 异步接口覆盖 20 家提供商
- dataclass 或 Pydantic 模型校验结构化输出
- 重试与 fallback 共享 max_attempts 与 total_timeout
- 核心包零依赖，按 extras 按需加载厂商 SDK

## 适用场景

- 在多个 LLM 提供商之间做 fallback 而不改业务代码
- 把模型返回解析为 Pydantic 模型并校验
- 本地 Ollama 离线环境配合统一接口调用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: AskAI is a typed Python SDK for OpenAI, Anthropic Claude, Google Gemini, Groq, Azure OpenAI, OpenRouter and OpenAI-c
> L44: |Validate JSON|Parse results into a dataclass or Pydantic model and handle validation errors.|

## 星数曲线

```mermaid
xychart-beta
    title "Hosseinghorbani0/ask-ai 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-18", "2027-01-02"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-04 15 → 2027-01-02 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `393939aac036` · [字段定义](../../DATASET.md)*
