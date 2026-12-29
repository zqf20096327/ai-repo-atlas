# kaiser-data/free-llm-proxy-router

⭐ 49 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/kaiser-data/free-llm-proxy-router) · 个人维护

**把多个免费 LLM 额度聚合为一个 OpenAI 兼容本地端点的 Go 代理**

单个静态 Go 二进制，将 Groq、Gemini、Cerebras、OpenRouter、NVIDIA 等 13 个提供商的免费推理额度合并为一个本地 OpenAI 兼容端点（localhost:8080/v1）。目录通过扫描各提供商模型 API 每周自动重建，覆盖约 370 个免费模型；按策略（coding/speed/long_context 等）排序并依次回退，依据 429/404/401 等错误类型决定冷却或换模型，流式响应透传 SSE。空闲内存约 11 MiB，提供 armv6/armv7/riscv64 等预编译包。仅支持官方免费 API key。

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

- 跨 13 个提供商的免费模型自动发现目录，每周扫描更新
- 按错误类型区分的回退机制：429 按重置时间冷却、404 冷却一小时、坏 key 换下一个 key
- 单文件静态 Go 二进制（约 9 MB），预编译覆盖 Pi Zero 至 riscv64 多种架构
- OpenAI 兼容端点与 SSE 流透传，支持 auto、策略名或指定模型

## 适用场景

- 让依赖单一免费额度的脚本或 agent 在触发限流后自动切换到其他免费模型
- 在树莓派等低配板子上为本地 agent 提供统一模型端点
- 给 Continue、Cline、Open WebUI 等工具接入多个免费 LLM 渠道

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **One Go binary turns every free LLM tier you have into a single OpenAI-compatible endpoint.**
> L92: LiteLLM and OmniRoute are great when you want hundreds of providers, paid-key budgets and a web dashboard. Small Go

## 星数曲线

```mermaid
xychart-beta
    title "kaiser-data/free-llm-proxy-router 星数(近 18 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 24 --> 51
    line [26, 27, 29, 31, 32, 34, 36, 39, 41, 42, 43, 45, 46, 48, 49, 48, 49, 49]
```

2026-11-30 26 → 2026-12-29 49（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `f956688cbc29` · [字段定义](../../DATASET.md)*
