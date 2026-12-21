# momijineko/llm-retry-proxy

⭐ 22 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/momijineko/llm-retry-proxy) · 个人维护 · 中文 README

**面向 LLM API 的本地反向代理：上游过载自动重试**

本地反向代理工具，将客户端请求透传到上游 LLM API：重试仅发生在首字节前，完整透传 SSE 流并在响应头附加重试次数。支持按状态码（503/502/504/529/429）以固定间隔、指数退避或 Retry-After 重试，支持多上游前缀路由、CSV 号池与在线同步号池的 Key 冷却切换，并按天输出 JSONL 日志（含 DLP 脱敏）与网页分析面板。README 提示竞速模式可能触发上游封号，项目仅供学习研究使用。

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

- 上游 5xx/429 自动重试（固定间隔、指数退避、Retry-After）
- SSE 流式透传，重试仅发生在首字节前
- 号池多 Key 故障转移与在线同步（Sub2API / AIHub / New API）
- JSONL 日志、DLP 脱敏与可视化分析面板

## 适用场景

- 客户端调用上游 LLM API 遇到 503/429 时自动等待重试
- 中转站场景下管理多个 Key，异常时自动切换
- 本地统一代理多个上游 LLM API 地址
- 留存请求明细日志并做可视化分析

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: 面向 LLM API 的本地反向代理转发工具：透明透传请求、响应与 SSE 流，在上游临时过载或限流时自动重试，并支持多上游路由、号池故障转移、JSONL 日志与可视化分析。
> L14: - 多上游前缀路由（`EXTRA_UPSTREAMS`）、号池多 Key 降级与在线同步（Sub2API / AIHub / New API）

## 星数曲线

```mermaid
xychart-beta
    title "momijineko/llm-retry-proxy 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-22 22 → 2026-12-21 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `faecce6de686` · [字段定义](../../DATASET.md)*
