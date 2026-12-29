# PerryLink/dsh-observe

⭐ 22 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/PerryLink/dsh-observe) · [官网](https://www.npmjs.com/package/dsh-observe) · 组织维护 · 中文 README

**DeepSeek Harness 的 OTel/Langfuse 可观测性导出插件**

面向 DeepSeek Harness 的纯后台服务型插件，只读订阅 session 生命周期事件，将每次 Agent 会话转译为 OpenTelemetry traces/metrics 与 Langfuse observations。构建 turn→step→tool/llm 嵌套 span 树，输出 token、上下文与自定义 pricing 费用指标；负载入队前经三层脱敏，采用异步批处理、本地有界离线缓冲（默认 10000 条）与指数退避重试。插件默认关闭，需显式启用并配置后端地址后才外发数据；不注册模型工具、命令或前端面板，依赖 DSH >=0.4.0-rc.1 与 Node >=24.9。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双栈标准导出：OTLP/HTTP JSON 与 Langfuse Ingestion API，可单开或双开
- 入队前三层脱敏：敏感键名打码、凭据正则清洗、按字段截断
- 异步批处理 + 本地有界离线缓冲 + 指数退避重试，后端抖动不阻塞主会话
- 纯 JavaScript 实现，零原生编译依赖

## 适用场景

- 把 DeepSeek Harness 的 Agent 会话接入 Jaeger/Grafana Tempo 等 OTel 后端
- 将 LLM 调用 trace 与 token/费用指标同步到 Langfuse 做观测
- 在数据外发前对 API Key、Token、私钥等凭据做自动脱敏
- 后端监控服务短暂宕机时本地缓冲遥测数据并自动重放

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L10: *OpenTelemetry (OTLP/HTTP) and Langfuse observability exporter for DeepSeek Harness: turn/step/tool/LLM spans, toke
> L24: `dsh-observe` 是面向 DeepSeek Harness 的纯后台服务型可观测性导出插件（不注册模型工具、不占用斜杠命令、不插入前端插槽）。它只读订阅 `session/event`、`session/flush` 与
> L64: - **双栈标准导出**：原生支持 OTLP/HTTP JSON（`/v1/traces` 与 `/v1/metrics`）及 Langfuse Ingestion API，可单开或双开，零原生二进制依赖。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-observe 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-10", "2026-12-28", "2026-12-29"]
    y-axis "stars" 17 --> 23
    line [18, 19, 21, 22, 22]
```

2026-11-30 18 → 2026-12-29 22（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `3d547df27ecf` · [字段定义](../../DATASET.md)*
