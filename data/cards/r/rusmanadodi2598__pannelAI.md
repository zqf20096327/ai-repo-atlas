# rusmanadodi2598/pannelAI

⭐ 49 · Go · MIT · 推送 2026-11-27 · [GitHub](https://github.com/rusmanadodi2598/pannelAI) · [官网](https://kentangtech.com) · 个人维护

**自托管 AI 网关：统一管理客户端访问、上游端点与模型选择**

基于 Go 的 AI 网关后端，将 Control Plane（管理 API：会话认证、gateway keys、provider 目录、上游端点管理）与 Data Plane（请求规范化、模型/combo 解析、端点与 key 选择、provider 格式转换、带重试的上游转发）在同一进程内逻辑分离。内嵌 39 个 provider 注册表，提供按 key 的熔断、Redis 粘性轮询、用量/配额/日志存储。Svelte 面板处于 U0 阶段（登录、gateway keys、安全设置），README 声明项目仍在开发中，部分流程尚未端到端验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内嵌 39 个 provider 的注册表，按 provider 提供插件接缝
- 多上游端点与多 key 聚合，按 key 熔断，Redis 粘性轮询
- OpenAI schema 入口路由：/chat/completions、/messages、/embeddings 等
- Control Plane 与 Data Plane 单进程逻辑分离，PostgreSQL/Redis 存储

## 适用场景

- 用单一网关统一管理多个上游端点与 API key 的访问
- 对 AI 请求做用量、延迟与日志的记录与配额追踪
- 按 combo 策略在多个上游候选间选择与切换

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L11: API Gateway AI berbasis Go untuk mengelola akses klien, provider, upstream endpoint, dan pemilihan model melalui sa
> L17: `app-serv/` sekarang mencakup P0 (config, migrasi, health/version, auth sesi, CRUD gateway keys) dan bagian P1: **r

## 星数曲线

```mermaid
xychart-beta
    title "rusmanadodi2598/pannelAI 星数(近 2 点)"
    x-axis ["2026-11-12", "2026-12-11"]
    y-axis "stars" 48 --> 50
    line [49, 49]
```

2026-11-12 49 → 2026-12-11 49（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `40c409f4900a` · [字段定义](../../DATASET.md)*
