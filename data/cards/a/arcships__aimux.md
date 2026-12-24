# arcships/aimux

⭐ 301 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/arcships/aimux) · 个人维护 · 中文 README

**给开发者提供一套 API 接入 331 个 LLM 服务商的 Rust 统一接入层**

Rust 编写的 LLM 服务统一接入层，将各 AI 服务商的 HTTP API 收敛为单一 `dyn LanguageModel` 接口。覆盖 331 个 provider 名称（284 个 OpenAI-compatible 预设 + 47 个 vendor 包），支持文本、流式、工具调用、嵌入、图像、语音、转录、视频、reranking 等模态。明确不做 agent 循环、RAG 或编排。提供 Node、Python、Swift、Kotlin、Flutter、Go、Java、C 八种语言绑定，内置 JSONL 请求记录与离线回放、路由/混合组合模型，测试使用 2,800+ 个预录响应、无需网络或 API key。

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

- 331 个 provider 名称，统一为可互换的 `LanguageModel` trait 接口
- 8 种语言绑定共享一个 Rust 核心（经 C ABI）
- 请求/响应记录到 JSONL 并可离线回放（无需网络与 API key）
- RouterModel（fallback 路由）与 MoaModel（多模型聚合）组合模型

## 适用场景

- 在一个代码库里切换/接入多家 LLM 服务商而无需改调用点
- 为回归测试离线回放录制的 API 响应
- 为调用配置带 fallback 的路由或多模型聚合
- 在多语言项目中复用同一套 LLM 调用接口

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L26: aimux is a Rust implementation of a unified LLM provider access layer. It
> L31: orchestration — it focuses exclusively on unifying service access. That is the
> L63: - **8 language bindings** from one core: Node, Python, Swift, Kotlin, Flutter,

## 星数曲线

```mermaid
xychart-beta
    title "arcships/aimux 星数(近 13 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-07", "2026-12-09", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-24"]
    y-axis "stars" 238 --> 306
    line [243, 268, 295, 296, 297, 298, 299, 300, 299, 300, 301, 300, 301]
```

2026-11-25 243 → 2026-12-24 301（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `8a701d32fb0b` · [字段定义](../../DATASET.md)*
