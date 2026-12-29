# MiddlePathLabs/gufo-dashboard

⭐ 14 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/MiddlePathLabs/gufo-dashboard) · 个人维护

**面向 Gufo 推理服务器的本地统计面板与 HTTP/SSE/WebSocket 代理**

为自托管 Gufo 推理服务器提供的本地监控面板与代理层：客户端经代理接入以记录 token 用量、吞吐、首 token 延迟、缓存命中与投机解码数据，按模型分别统计并做缓存命中对比分析；支持多后端按 model 字段路由、可选问答内容捕获（默认关闭）与 SQLite 存储及按日汇总。运行需已有 Gufo 服务器（推荐 0.5.0+），无内置认证与 TLS，部署范围限定可信本地/内网。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 经代理统计 token 用量、吞吐、TTFT、缓存命中与投机解码，按模型分离
- HTTP/SSE/WebSocket 全代理，支持多后端按 model 字段自动路由
- 可选实验性 projection 端口与 LoRA/steering 别名路由
- SQLite 存储与内容捕获的保留/删除控制，隐私边界文档化

## 适用场景

- 自托管 Gufo 服务器时追踪各模型的吞吐与延迟
- 通过代理评估 prompt 缓存对首 token 延迟的影响
- 多台推理服务器经同一 OpenAI 兼容 URL 路由并监控
- A/B 对比开启/关闭 projection 推理的请求表现

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: A local statistics dashboard and HTTP, SSE, and WebSocket proxy for Gufo
> L4: inference servers. Route clients through the dashboard to track token usage,
> L16: - Proxies HTTP responses, SSE streams, and bidirectional WebSocket messages

## 星数曲线

```mermaid
xychart-beta
    title "MiddlePathLabs/gufo-dashboard 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-05", "2026-12-18", "2026-12-29"]
    y-axis "stars" 9 --> 15
    line [10, 11, 12, 14, 14]
```

2026-11-30 10 → 2026-12-29 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `86ee9c5aea8c` · [字段定义](../../DATASET.md)*
