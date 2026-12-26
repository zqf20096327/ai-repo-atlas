# Chleba/ollamaMQ

⭐ 133 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Chleba/ollamaMQ) · 个人维护

**LLM 后端代理：为多用户共享 Ollama 等实例做公平排队与调度**

用 Rust 编写的异步消息队列调度器与负载均衡器，部署在 Ollama、LM Studio 等本地 LLM API 实例之前：按用户（X-User-ID 头）各自维护 FIFO 队列，以公平份额轮转加最少连接策略将请求并行分发到多个后端，并按模型名称感知路由到已加载该模型的后端。提供每模型并发上限、后端健康检查、失败冷却重排队、VIP/Boost 优先级，以及实时 TUI 仪表盘和 /ui 网页面板。安装走 cargo、源码或 Docker 镜像。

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

- 按用户公平份额调度：负载评分每 5 分钟减半，单人无法垄断后端
- 模型感知路由：优先派发给已加载该模型的后端，避免反复换载
- 聚合 /api/tags 与 /v1/models 列表，合并去重全部兼容后端
- TUI/网页仪表盘实时监控队列、健康与吞吐，可远程加载/卸载模型

## 适用场景

- 团队多人共享几台本地 Ollama/LM Studio 服务器时不被互相挤占
- 把多个混合后端统一暴露为一个 OpenAI 兼容端点给客户端接入
- 需要观测各后端负载、队列深度并手动控制模型加载

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: `ollamaMQ` is a high-performance, asynchronous message queue dispatcher and load balancer designed to sit in front o
> L29: - **OpenAI Compatibility**: Supports standard OpenAI-compatible endpoints.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c1b393099315` · [字段定义](../../DATASET.md)*
