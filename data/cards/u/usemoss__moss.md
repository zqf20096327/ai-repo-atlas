# usemoss/moss

⭐ 6,386 · Python · BSD-2-Clause · 推送 2026-12-29 · [GitHub](https://github.com/usemoss/moss) · [官网](https://moss.dev) · 组织维护

**面向语音与长时 agent 的低延迟托管 LLM 推理 API**

Moss Inference 是托管式 LLM 推理服务：在单一平台上将模型与检索、action 工具、嵌入/SLM 同机部署以降低延迟，支持在请求中命名索引使网关在回答前执行检索。提供 Python/JS/Elixir/Swift SDK 与 OpenAI 兼容 API，可复用现有 OpenAI 客户端仅改 base URL。调用按项目 credit 计费，需注册获取 project id/key。仓库本身只含客户端、示例与集成，不含网关和模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API，现有 OpenAI SDK 改 base URL 即可使用
- 内置检索：请求中命名索引，网关先检索再作答
- Python/JavaScript/Elixir/Swift 多语言 SDK
- SDK 可脱离 Inference 在本地进程内搜索索引

## 适用场景

- 构建实时语音 agent 并要求低首 token 延迟
- 基于自有 FAQ 索引生成有依据的回答
- 通过 recipes 接入 LangChain、Vercel AI SDK 等 agent 框架

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L14: Low-latency LLM inference with built-in retrieval for real-time and long-running agents.
> L111: Moss Inference is a hosted API. This repo has the clients, examples and integrations, not the gateway or models.
> L55: Runnable versions, with streaming, are in `examples/inference/quickstart/`. Already using the OpenAI SDK? Keep it a

## 星数曲线

```mermaid
xychart-beta
    title "usemoss/moss 星数(近 26 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 645 --> 6937
    line [1169, 1179, 1187, 1191, 1193, 1197, 3579, 4165, 4618, 5394, 5632, 5969, 6003, 6135, 6174, 6273, 6411, 6413, 6408, 6409, 6407, 6402, 6398, 6394, 6388, 6386]
```

2026-12-02 1,169 → 2026-12-31 6,386（+5,217）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `9c0ea6597958` · [字段定义](../../DATASET.md)*
