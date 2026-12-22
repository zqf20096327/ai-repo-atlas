# kaiser-data/free-llm-proxy-router

⭐ 46 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/kaiser-data/free-llm-proxy-router) · 个人维护

**把各家免费 LLM 额度聚合成一个 OpenAI 兼容端点的 Go 代理**

一个静态编译的 Go 二进制，扫描各家服务商的模型 API 自动发现免费模型（约 437 个、15 家），暴露为一个 localhost 上的 OpenAI 兼容端点。按策略（如 largest context first）排序模型并逐个回退：对 429 按服务商重置时间冷却、404 将模型停用一小时、坏 key 换下一个 key，客户端始终收到正常的 200。路由开销亚毫秒级，空闲内存约 11 MiB，提供 armv6/armv7/riscv64 等预编译包。仅支持官方免费额度，不做 OAuth 或会话复用；所有上游失败时返回 503 而非编造回答。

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

- 自动扫描服务商模型 API 发现 437 个免费模型，每周重建目录
- 按错误类型差异化回退：429 等重置、404 冷却、坏 key 轮换
- 单文件静态二进制（约 9 MB），无运行时、无数据库，支持 Pi Zero/RISC-V 预编译
- SSE 流式透传，首个内容块前仍可回退

## 适用场景

- 把多个免费 LLM 额度聚合成一个本地端点给脚本或 agent 使用
- 在 Pi Zero 等小板子上给本地 agent 提供带回退的模型 API
- GUI 工具（Continue/Cline/Open WebUI 等）通过 OpenAI 兼容配置接入免费模型
- 避免单个免费额度限流导致任务中断

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **One Go binary turns every free LLM tier you have into a single OpenAI-compatible endpoint.**
> L43: |**Fallback that reads the error**|A `429` waits out the provider's own reset time, a `404` retires the model for a
> L90: LiteLLM and OmniRoute are great when you want hundreds of providers, paid-key budgets and a web dashboard. Small Go

## 星数曲线

```mermaid
xychart-beta
    title "kaiser-data/free-llm-proxy-router 星数(近 16 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 19 --> 48
    line [21, 23, 26, 27, 29, 31, 32, 34, 36, 39, 41, 42, 43, 45, 46, 46]
```

2026-11-23 21 → 2026-12-22 46（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `44f7451db1c9` · [字段定义](../../DATASET.md)*
