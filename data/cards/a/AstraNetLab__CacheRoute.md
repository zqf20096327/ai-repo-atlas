# AstraNetLab/CacheRoute

⭐ 313 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/AstraNetLab/CacheRoute) · 组织维护

**跨 LLM 系统复用 KV cache 的调度框架，面向知识密集型服务**

基于 vLLM 与 LMCache 构建的轻量 LLM 调度框架，由 Scheduler、Proxy、Instance、KDN Server 四类组件组成，提供全局路由、本地注入决策与 KV cache 管理。对每个请求，按任务队列、计算负载与网络负载在文本注入与 KVCache 注入之间动态选择，并用专用 KDN 服务器注册、存储与注入可复用知识的 KV cache 块。提供 OpenAI 兼容请求入口、浏览器端 Proxy 观测面板与可选资源仪表盘；部署依赖 Redis、CUDA 环境与 Docker 容器流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按实时计算/网络负载在文本注入与 KVCache 注入间动态决策
- KDN 服务器跨 LLM 系统注册、存储、查询与注入 KV cache 块
- Scheduler 面向知识的跨系统路由与 OpenAI 兼容请求接口
- Proxy 浏览器观测面板与可选 Instance 资源仪表盘

## 适用场景

- 部署浏览器 AI 或知识问答等大量请求复用相同外部知识的服务
- 用 KV cache 复用替代重复长 prompt 的预填充计算
- 在多 LLM 实例间按知识可用性与负载路由请求

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L37: CacheRoute is a lightweight LLM scheduling framework built on vLLM and LMCache to enable flexible KV cache reuse ac
> L39: CacheRoute addresses this problem by using dedicated servers to store KVCache blocks for popular knowledge. For eac
> L5:  Built on vLLM and LMCache. Designed for compute-network-aware knowledge injection across LLM systems.

## 星数曲线

```mermaid
xychart-beta
    title "AstraNetLab/CacheRoute 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 287 --> 315
    line [289, 290, 292, 293, 295, 298, 299, 300, 302, 303, 305, 307, 308, 310, 311, 312, 310, 311, 301, 302, 303, 305, 306, 309, 310, 312, 313]
```

2026-11-27 289 → 2026-12-26 313（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `03a656d6e9d2` · [字段定义](../../DATASET.md)*
