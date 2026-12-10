# aidreamy/aiface

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/aidreamy/aiface) · 个人维护

**Rust 的多供应商 LLM 客户端库：一个 Connector 接入 28+ 提供商**

面向 Rust 开发者的独立 connector crate：单个客户端通过原生适配器接入 Claude/OpenAI/Gemini，并覆盖所有 OpenAI 兼容端点（DeepSeek、Groq、xAI、Ollama、vLLM 等 30 个供应商），换一个名称即可切换后端。提供流式输出（带 429/5xx/网络错误自动重试与中断标记）、工具调用、embeddings、token 用量与成本追踪、上下文窗口发现与超限分类、OAuth（PKCE/Device Grant，token 存 OS keyring）、内联多模态图像与图像生成，以及 System One 决策模型的统一 decide 接口。应用无关，身份与密钥存储由宿主应用提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 Connector 覆盖 30 个供应商，改名称即可切换后端
- 流式输出带 429/5xx/网络错误自动重试与 reset 标记
- OAuth 内置（Authorization Code + PKCE、Device Grant），token 存 OS keyring
- System One 决策模型统一 decide 契约，输出带概率的 typed decisions

## 适用场景

- 在 Rust 应用中用一套类型安全 API 接入多家 LLM 供应商
- 需要流式输出在限流/网络错误后自动重试恢复的场景
- 管理多供应商的 token 用量与成本追踪
- 调用决策模型获得带概率的结构化决策结果

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: A unified multi-provider LLM client for Rust — one [`Connector`], three
> L12: embeddings, token usage and cost tracking. It is application-agnostic — the

## 星数曲线

```mermaid
xychart-beta
    title "aidreamy/aiface 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `9a689a971bde` · [字段定义](../../DATASET.md)*
