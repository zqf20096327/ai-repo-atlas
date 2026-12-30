# arcships/aimux

⭐ 302 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/arcships/aimux) · 个人维护 · 中文 README

**Rust 编写的统一 LLM 服务接入层：一套 API 接入 325+ 服务商**

aimux 用 Rust 实现统一的 LLM 服务商访问层，将各服务商的 HTTP API 折叠为单一 `dyn LanguageModel` 接口，覆盖 332 个 provider 名称（285 个 OpenAI 兼容预设 + 47 个 vendor 包）。它不构建 agent 循环、RAG 或编排，仅聚焦服务接入统一；内置请求/响应记录与离线回放、会话分组、路由回退与 mixture-of-agents 组合模型。提供 Node/Python/Swift/Kotlin/Flutter/Go/Java/C 八种语言绑定及浏览器调试控制台，测试使用 2,800+ 录制回放卡带，无需网络与 API key。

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

- 一套接口接入 332 个 provider 名称，含 Ollama/vLLM 等本地引擎预设
- 8 种语言绑定共享同一 Rust 核心，另有浏览器端模型调用调试台
- 请求/响应记录为 JSONL 并可离线回放，测试无需网络与 API key
- RouterModel 回退路由与 MoaModel 并行聚合均为普通 LanguageModel

## 适用场景

- 在多服务商之间用统一接口切换调用而不改业务代码
- 为跨语言项目（Node/Python/Go/Java 等）提供同一套 LLM 接入层
- 录制真实 API 响应用于离线回归测试与故障取证

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L27: aimux is a Rust implementation of a unified LLM provider access layer. It
> L31: Unlike **rig** or **langchain**, aimux does **not** build agent loops, RAG, or
> L32: orchestration — it focuses exclusively on unifying service access. That is the

## 星数曲线

```mermaid
xychart-beta
    title "arcships/aimux 星数(近 10 点)"
    x-axis ["2026-12-01", "2026-12-07", "2026-12-09", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-24", "2026-12-28", "2026-12-30"]
    y-axis "stars" 297 --> 303
    line [298, 299, 300, 299, 300, 301, 300, 301, 302, 302]
```

2026-12-01 298 → 2026-12-30 302（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d93379e4ae99` · [字段定义](../../DATASET.md)*
