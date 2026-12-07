# arcships/aimux

⭐ 299 · Rust · MIT · 推送 2026-12-03 · [GitHub](https://github.com/arcships/aimux) · 个人维护 · 中文 README

**给开发者提供 Rust 编写的统一 LLM 接入层，一套 API 接入 330 家服务商**

aimux 是用 Rust 实现的统一 LLM 服务商接入层，将各 AI 服务商的 HTTP API 收敛到单一 `dyn LanguageModel` 接口，覆盖 330 个 provider 名称（283 个 OpenAI 兼容预设 + 47 个 vendor 包），支持文本、流式、工具调用、嵌入、图像、语音、转写、视频、重排等多模态操作。它不构建 agent 循环、RAG 或编排（README 明确与 rig/langchain 的区别），只做服务接入统一。内置请求/响应 JSONL 录制与离线重放、会话分组、缓存命中检测、路由回退与 MoA 组合模型，通过一个 Rust 核心提供 Node/Python/Swift/Kotlin/Flutter/Go/Java/C 八种语言绑定及浏览器控制台。0.7 为破坏性版本，迁移需查阅升级指南。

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

- 330 个 provider 名称统一接入，含 283 个 OpenAI 兼容预设与 47 个 vendor 包
- 8 种语言绑定共享同一 Rust 核心（Node/Python/Swift/Kotlin/Flutter/Go/Java/C）
- 请求/响应 JSONL 录制与离线重放，测试无需网络与 API key（2,800+ cassettes）
- RouterModel 回退路由与 MoaModel 并行聚合组合模型

## 适用场景

- 在 Rust 项目中用一套接口调用多家 LLM 服务商并按名称切换 provider
- 对 LLM 请求/响应做录制回放用于回归测试与事故取证
- 需要路由回退或多参考模型聚合时使用组合模型
- 在 Node/Python/Flutter 等多语言项目中复用同一接入核心

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L24: aimux is a Rust implementation of a unified LLM provider access layer. It
> L28: Unlike **rig** or **langchain**, aimux does **not** build agent loops, RAG, or
> L61: - **8 language bindings** from one core: Node, Python, Swift, Kotlin, Flutter,

## 星数曲线

```mermaid
xychart-beta
    title "arcships/aimux 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-07"]
    y-axis "stars" 195 --> 308
    line [204, 243, 268, 295, 296, 297, 298, 299]
```

2026-11-07 204 → 2026-12-07 299（+95）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `06edb86ba474` · [字段定义](../../DATASET.md)*
