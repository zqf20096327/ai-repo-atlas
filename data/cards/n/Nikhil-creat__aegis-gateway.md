# Nikhil-creat/aegis-gateway

⭐ 4 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Nikhil-creat/aegis-gateway) · [官网](https://aegis-gateway-web.vercel.app) · 个人维护

**LLM 网关：按请求自动路由到最便宜的可用模型并记录成本**

一个 FastAPI 实现的 LLM 网关，将每个请求路由到能完成它的最便宜模型，在 Groq 与 Gemini 之间故障转移，按调用记录模型、token、延迟与成本，并以固定 30 任务的 agent 评测集作为 CI 门槛。机制包括难度启发式评分路由、五种策略、SQLite 请求日志、精确匹配缓存、PII 脱敏与注入防火墙，以及约 4.2k 参数的字符级 CNN 学习型路由原型。未实现 SSE 流式、PostgreSQL 等；结果数据来自确定性 mock 提供方。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五种路由策略：smart-router、always-cheap、always-strong、latency-optimized、privacy-strict
- 429/5xx/timeout 故障转移与 cooldown 机制，SQLite 记录每次调用含成本
- 30 任务 agent 评测集（正确性/轨迹/合规三个确定性打分器）作为 CI 门槛
- 通过 stdio 提供 MCP 服务器，暴露四个工具给任意 MCP 客户端

## 适用场景

- 为自己的 LLM 应用按请求自动选择便宜或强模型以控制成本
- 在服务提供商限流或超时时自动切换到备用模型
- 在 CI 中用固定任务集守护 agent 的通过率与成本

## 场景标签

`模型网关` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Auto-routing, LLMOps and agent evals in one gateway.** A FastAPI service that sends each LLM request to the cheape
> L29: |Routing|Heuristic difficulty score (length, code, math, multi-step cues, JSON constraint) → fast or reasoning tier

## 星数曲线

```mermaid
xychart-beta
    title "Nikhil-creat/aegis-gateway 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-22"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-13 4 → 2026-12-22 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `3b8778adc5bb` · [字段定义](../../DATASET.md)*
