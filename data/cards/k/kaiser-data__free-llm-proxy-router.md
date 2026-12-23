# kaiser-data/free-llm-proxy-router

⭐ 48 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/kaiser-data/free-llm-proxy-router) · 个人维护

**把各家免费 LLM 额度聚合成一个 OpenAI 兼容本地端点的 Go 代理**

单个静态 Go 二进制，本地运行于 localhost:8080/v1，将 Groq、Gemini、Cerebras、OpenRouter、Mistral、NVIDIA 等 15 家官方免费层聚合为一个 OpenAI 兼容端点。通过每周扫描各提供商模型 API 自动发现约 420 个免费模型，按策略（coding/speed/long_context 等）排序后逐个回退；能解读 429/404/401/5xx 等上游错误并按各自语义做冷却、换 key、换模型，客户端始终看到正常 200。二进制约 9 MB、空闲内存约 11 MiB，提供 armv6/armv7/arm64/riscv64 等预编译包，可在 Pi Zero 上运行；全部失败时返回 503 与 Retry-After。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动发现 15 家提供商约 420 个免费模型，目录每周重建
- 按错误语义回退：429 等待重置时间、404 冷却一小时、坏 key 换下一个
- 提供 model:auto、策略路由与 SSE 流式透传
- 静态单二进制，支持 Pi Zero（armv6）与 RISC-V 等小板

## 适用场景

- 让依赖免费 LLM 层的脚本或 coding agent 在限流时自动切换继续工作
- 在 Pi Zero 等小板旁为本地 agent 提供一个稳定的模型端点
- GUI 工具（Continue/Cline/Open WebUI 等）通过 OpenAI 兼容接入多免费模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **One Go binary turns every free LLM tier you have into a single OpenAI-compatible endpoint.**
> L70: 1. **Your tool** sends a normal OpenAI chat request, with `model` set to `auto`, a strategy (`coding`, `speed`, `lo

## 星数曲线

```mermaid
xychart-beta
    title "kaiser-data/free-llm-proxy-router 星数(近 16 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23"]
    y-axis "stars" 19 --> 50
    line [21, 23, 26, 27, 29, 31, 32, 34, 36, 39, 41, 42, 43, 45, 46, 48]
```

2026-11-24 21 → 2026-12-23 48（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `921276bb0edf` · [字段定义](../../DATASET.md)*
