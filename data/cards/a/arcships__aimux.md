# arcships/aimux

⭐ 301 · Rust · MIT · 推送 2026-12-14 · [GitHub](https://github.com/arcships/aimux) · 个人维护 · 中文 README

**Rust 编写的统一 LLM 接入层：一套 API 覆盖 330 个服务商**

aimux 将各 AI 服务商的 HTTP API 收敛为单一 `dyn LanguageModel` 接口，覆盖 330 个 provider 名称（283 个 registry 支持的 OpenAI 兼容预设 + 47 个 vendor 包），支持文本、流式、工具调用、embedding、图像、语音、转录、视频、rerank 与 realtime 转录会话。内置可观测性（JSONL 记录与离线重放、会话分组、prompt-cache 命中检测）与组合模型（带 fallback 的 RouterModel、mixture-of-agents 式 MoaModel）。明确不做 agent 循环、RAG 与编排。提供 Node/Python/Swift/Kotlin/Flutter/Go/Java/C 共 8 种语言绑定及浏览器调试控制台。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 330 个 provider 名称接入，Ollama/vLLM 等本地引擎作为预设提供
- 8 种语言绑定共享同一 Rust 核心（C ABI 路径）
- 请求/响应可记录为 JSONL 并离线重放，测试无需网络与 API key
- RouterModel（fallback 路由）与 MoaModel（并行聚合）组合模型

## 适用场景

- 在多服务商之间以统一接口调用并按名称切换 LLM
- 无网络环境下用重放 cassette 做回归测试与 CI
- 为上游应用做带 fallback 的请求路由
- 在 Node/Python/Java 等多语言项目中复用同一接入层

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L26: aimux is a Rust implementation of a unified LLM provider access layer. It
> L31: orchestration — it focuses exclusively on unifying service access. That is the
> L63: - **8 language bindings** from one core: Node, Python, Swift, Kotlin, Flutter,

## 星数曲线

```mermaid
xychart-beta
    title "arcships/aimux 星数(近 11 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-07", "2026-12-09", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 238 --> 306
    line [243, 268, 295, 296, 297, 298, 299, 300, 299, 300, 301]
```

2026-11-20 243 → 2026-12-19 301（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `df8bdd8a7232` · [字段定义](../../DATASET.md)*
