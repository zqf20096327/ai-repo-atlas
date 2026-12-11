# arcships/aimux

⭐ 300 · Rust · MIT · 推送 2026-12-09 · [GitHub](https://github.com/arcships/aimux) · 个人维护 · 中文 README

**Rust 统一 LLM 接入层：一套 API 接入 330 家服务商**

用 Rust 实现的统一 LLM 服务接入层，将各 AI 服务商的 HTTP API 收敛为单一 LanguageModel trait，上游调用点无需改动即可替换服务商。覆盖 330 个服务商名称（283 个 OpenAI-compatible 预设 + 47 个厂商包），支持文本、流式、工具调用、嵌入、图像、语音、转录、视频等操作。通过 C ABI 提供 Node/Python/Swift/Kotlin/Flutter/Go/Java/C 八种绑定。不构建 agent 循环、RAG 或编排，仅聚焦服务接入统一；0.8.0 对 Rust crate 结构为破坏性版本。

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

- 330 个服务商名称：283 个 registry 预设 + 47 个厂商包
- 8 种语言绑定（Node/Python/Swift/Kotlin/Flutter/Go/Java/C）
- 请求/响应可记录为 JSONL 并离线回放，无需网络与 API key
- RouterModel（fallback 路由）与 MoaModel（mixture-of-agents）组合模型

## 适用场景

- 为多语言应用提供统一的 LLM 服务商接入接口
- 在调用点不变的情况下切换底层 AI 服务商
- 用录制回放做无网络的回归测试与 CI

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L26: aimux is a Rust implementation of a unified LLM provider access layer. It
> L31: orchestration — it focuses exclusively on unifying service access. That is the
> L63: - **8 language bindings** from one core: Node, Python, Swift, Kotlin, Flutter,

## 星数曲线

```mermaid
xychart-beta
    title "arcships/aimux 星数(近 9 点)"
    x-axis ["2026-11-12", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-07", "2026-12-09", "2026-12-11"]
    y-axis "stars" 238 --> 305
    line [243, 268, 295, 296, 297, 298, 299, 300, 300]
```

2026-11-12 243 → 2026-12-11 300（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `a00fabeb31b5` · [字段定义](../../DATASET.md)*
