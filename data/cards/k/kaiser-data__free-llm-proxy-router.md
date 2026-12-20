# kaiser-data/free-llm-proxy-router

⭐ 45 · Go · MIT · 推送 2026-12-19 · [GitHub](https://github.com/kaiser-data/free-llm-proxy-router) · 个人维护

**把多个免费 LLM 额度聚合为一个 OpenAI 兼容本地端点的 Go 代理**

单个静态 Go 二进制，作为本地代理运行，把用户持有的各提供商官方免费额度（API key）统一暴露为一个 OpenAI 兼容端点 localhost:8080/v1。核心机制：目录按策略排序免费模型，fallback 链按 429/404/401/403/5xx/超时等状态做模型与 key 的冷却切换；免费模型目录通过扫描提供商模型 API 每周重建（约 437 个模型、15 个提供商）。支持 SSE 流透传、多策略（coding/speed/long_context）与跨重启持久化的冷却与可靠性分数。预编译覆盖 amd64/arm64/armv6/armv7/riscv64 及 Windows，另可从源码交叉编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单静态二进制约 9 MB，无运行时、无数据库，空载内存约 12 MB
- 每周扫描提供商模型 API 自动重建免费模型目录
- 429/404/401 等错误驱动的模型与 key 冷却及 fallback 链
- 提供 auto、coding、speed、long_context 等路由策略

## 适用场景

- 让编码 agent 在单一免费额度限流后自动切换到下一家
- 在树莓派等小板上为本地 agent 提供统一模型端点
- GUI/CLI 工具通过 OpenAI 兼容配置接入多个免费额度

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **One Go binary turns every free LLM tier you have into a single OpenAI-compatible endpoint.**
> L64: 1. **Your tool** sends a normal OpenAI chat request, with `model` set to `auto`, a strategy (`coding`, `speed`, `lo
> L84: LiteLLM and OmniRoute are great when you want hundreds of providers, paid-key budgets and a web dashboard. This pro

## 星数曲线

```mermaid
xychart-beta
    title "kaiser-data/free-llm-proxy-router 星数(近 17 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 16 --> 47
    line [18, 19, 21, 23, 26, 27, 29, 31, 32, 34, 36, 39, 41, 42, 43, 45, 45]
```

2026-11-21 18 → 2026-12-20 45（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `94361f645610` · [字段定义](../../DATASET.md)*
