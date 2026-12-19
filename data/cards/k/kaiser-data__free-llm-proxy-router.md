# kaiser-data/free-llm-proxy-router

⭐ 45 · Go · MIT · 推送 2026-12-18 · [GitHub](https://github.com/kaiser-data/free-llm-proxy-router) · 个人维护

**把多个免费 LLM 额度聚合成一个 OpenAI 兼容端点的本地代理**

单个静态 Go 二进制（约 8.5 MB，空闲内存约 12 MB），将 Groq、Gemini、OpenRouter、Cerebras、Mistral 等官方免费额度聚合为本地 OpenAI 兼容端点。每周扫描各 provider 的模型 API 生成免费模型目录（437 个模型/15 个 provider），按策略排序并提供 fallback 链：429/404/401 等错误触发冷却与重试，流式请求在首个内容块前仍可切换。面向使用脚本或 coding agent 依赖免费额度的开发者，尤其适配树莓派、RISC-V 小板等低内存设备。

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

- 单静态二进制，空闲约 12 MB 内存，预编译覆盖 armv6/riscv64 等架构
- 429 冷却、多 key 轮换、模型下线一小时冷却的 fallback 链机制
- 自动扫描 provider 模型 API，每周重建免费模型目录
- 支持 coding/speed/long_context 等路由策略与 agent profile

## 适用场景

- 给依赖免费额度的脚本或 coding agent 提供统一本地端点
- 在 Pi Zero/RISC-V 小板上与 PicoClaw 同板运行提供模型 API
- GUI 工具（Continue、Cline、Open WebUI）接入本地 OpenAI 兼容 provider

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **One Go binary turns every free LLM tier you have into a single OpenAI-compatible endpoint.**
> L50: Groq, Google AI Studio, Cerebras, OpenRouter, Mistral and NVIDIA all give away LLM inference on official API keys. 
> L64: 1. **Your tool** sends a normal OpenAI chat request, with `model` set to `auto`, a strategy (`coding`, `speed`, `lo

## 星数曲线

```mermaid
xychart-beta
    title "kaiser-data/free-llm-proxy-router 星数(近 16 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 16 --> 47
    line [18, 19, 21, 23, 26, 27, 29, 31, 32, 34, 36, 39, 41, 42, 43, 45]
```

2026-11-20 18 → 2026-12-19 45（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `99bf3b733590` · [字段定义](../../DATASET.md)*
