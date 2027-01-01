# JPPhoto/reallms-gateway

⭐ 5 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/JPPhoto/reallms-gateway) · 个人维护

**面向开发者的多后端 LLM 网关：策略选路与连接级故障转移**

以 FastAPI/Uvicorn/HTTPX 构建的 Python 网关，置于多个 LLM 后端之前，暴露 OpenAI 兼容的 /v1/chat/completions 与 /v1/models 两个端点。按声明的目的地组织模型分组，以 precedence/largest-context/round-robin 策略选择后端，仅在连接层做 failover（读取超时、HTTP 错误、流中断原样转发）。支持 SIGHUP 热重载、可 probe 目的地、上游密钥管理，并可将 opencode provider 集合烘焙进配置；不管理模型生命周期，仅路由。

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

- OpenAI 兼容端点：chat completions（流式/非流式）与 models 列表
- 策略化后端选择与连接级 failover，SIGHUP 原子热重载配置
- opencode provider 集合一键烘焙为目的地配置
- 上游密钥的常量时间比较与文件-only 密钥来源

## 适用场景

- 把多个本地/远程 OpenAI 兼容推理服务聚合为一个统一端点
- 为模型分组配置优先级或轮询策略并自动跳过宕机后端
- 以只路由不改后端的方式整合已有推理基础设施

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: A Python OpenAI-compatible gateway in front of multiple LLM backends. Endpoints
> L8: failover decide which backend serves each request. Configurations reload live
> L9: on SIGHUP. The gateway routes; it never manages model lifetimes - backends and

## 星数曲线

```mermaid
xychart-beta
    title "JPPhoto/reallms-gateway 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2027-01-01"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-26 3 → 2027-01-01 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f4ecbc74a322` · [字段定义](../../DATASET.md)*
