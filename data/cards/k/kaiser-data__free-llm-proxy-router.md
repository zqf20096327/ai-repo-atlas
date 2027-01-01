# kaiser-data/free-llm-proxy-router

⭐ 51 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/kaiser-data/free-llm-proxy-router) · 个人维护

**把多家免费 LLM 限频额度串成一个 OpenAI 兼容端点的轻量代理**

Go 编写的本地 LLM 代理与网关：扫描 13 家提供商的模型 API 自动发现 376 个免费模型，暴露一个 OpenAI 兼容端点；请求按策略（coding/speed/long_context 等）排序免费模型并依次回退，按上游错误类型（429/404/401/5xx 等）执行冷却、换 key、换模型，向客户端只返回正常响应或 503。单个约 9 MB 静态二进制，空闲内存约 11 MiB，提供 armv6/riscv64 等多平台预编译包，可在树莓派 Zero 2 W 上运行。面向使用免费 LLM 额度的脚本与 agent 用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动发现 13 家提供商的 376 个免费模型，每周重扫
- 按错误类型处理回退：429 等待重置、404 冷却一小时、坏 key 换下一个
- 单个约 9 MB 静态 Go 二进制，空闲约 11 MiB 内存，无运行时无数据库
- 支持 Pi Zero（armv6）到 riscv64 的多平台预编译包与 .deb/.rpm/.apk

## 适用场景

- 让编码 agent 在单个免费额度用尽后自动切到下一个免费模型
- 为多个本地工具统一提供 localhost:8080/v1 一个接入点
- 在树莓派或 RISC-V 小板子上给本地 agent 提供模型 API

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A free LLM router and proxy: one OpenAI-compatible API endpoint for Groq, Gemini, OpenRouter, Cerebras, NVIDIA and
> L57: This proxy does that once, locally, for every tool you use.
> L69: 1. **Your tool** sends a normal OpenAI chat request, with `model` set to `auto`, a strategy (`coding`, `speed`, `lo

## 星数曲线

```mermaid
xychart-beta
    title "kaiser-data/free-llm-proxy-router 星数(近 17 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 27 --> 53
    line [29, 31, 32, 34, 36, 39, 41, 42, 43, 45, 46, 48, 49, 48, 49, 50, 51]
```

2026-12-03 29 → 2027-01-01 51（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `ac6ad8ea5e8f` · [字段定义](../../DATASET.md)*
