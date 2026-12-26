# Chleba/ollamaMQ

⭐ 133 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Chleba/ollamaMQ) · 个人维护

**多用户共享 Ollama/LM Studio 后端的公平排队代理与 TUI 监控**

用 Rust 编写的异步消息队列调度器与负载均衡器，部署在一或多个 Ollama/LM Studio 等后端之前：按用户（X-User-ID 头）维护 FIFO 队列，用 fair-share 轮询与最少连接策略向多个后端并行分发请求；按模型名做确定性路由，仅将请求发往已列出该模型且 API 类型兼容的后端。附带实时 TUI 与 Web 仪表盘、每 10 秒健康检查、5xx 退避冷却、模型加载/卸载控制，以及合并去重的模型列表端点。以 cargo、源码构建或 Docker 镜像分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- per-user fair-share 队列与最少连接+轮询调度
- 模型感知路由：区分 Ollama /api/* 与 OpenAI /v1/* 后端并按已加载状态选择
- 10 秒并发健康探测、5xx 指数冷却重排与不可满足请求的 503 快速失败
- TUI/Web 双仪表盘，支持从界面加载/卸载后端模型

## 适用场景

- 团队多人共享少数本地 LLM 后端时避免互相抢占
- 把 Ollama 与 LM Studio 混合后端统一到一个入口端点
- 需要查看队列深度、后端健康与吞吐的实时监控

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: `ollamaMQ` is a high-performance, asynchronous message queue dispatcher and load balancer designed to sit in front o
> L11: - **Multi-Backend Load Balancing**: Distribute requests across multiple Ollama or LM Studio instances using a **Lea

## 星数曲线

```mermaid
xychart-beta
    title "Chleba/ollamaMQ 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-15", "2026-12-22", "2026-12-23", "2026-12-26"]
    y-axis "stars" 131 --> 135
    line [132, 133, 134, 132, 133, 133]
```

2026-11-27 132 → 2026-12-26 133（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ffca3503193e` · [字段定义](../../DATASET.md)*
