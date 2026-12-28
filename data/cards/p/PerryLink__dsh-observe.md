# PerryLink/dsh-observe

⭐ 22 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/PerryLink/dsh-observe) · [官网](https://www.npmjs.com/package/dsh-observe) · 个人维护 · 中文 README

**为 DeepSeek Harness 会话生成 OTLP/Langfuse 观测数据的插件**

面向 DeepSeek Harness 的纯后台可观测性导出插件：只读订阅会话生命周期事件，把每次 Agent 会话转译为 OpenTelemetry traces/metrics 与 Langfuse observations，按 turn→step→tool/llm 构建嵌套调用树并输出 token 与费用指标。负载入队前经三层脱敏（敏感键名、凭据正则、截断），采用异步批处理、本地有界离线缓冲与指数退避重试；默认关闭，需显式启用并配置后端。零原生二进制依赖，Node >=24.9。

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

- 双栈导出：OTLP/HTTP JSON 与 Langfuse Ingestion API，可单开或双开
- turn→step→tool/llm 嵌套 span 树，含 token、上下文与自定义 pricing 费用指标
- 入队前三层脱敏；异步批处理与 10000 条有界离线缓冲、指数退避重试
- prompt/completion/reasoning 采集默认关闭，按需开启

## 适用场景

- 为 DeepSeek Harness 的 Agent 会话接入 Jaeger/Grafana Tempo 等监控平台
- 将 LLM 调用轨迹同步到 Langfuse 做观测分析
- 后端监控服务不稳定时保留本地缓冲并自动重放遥测数据

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L24: `dsh-observe` 是面向 DeepSeek Harness 的纯后台服务型可观测性导出插件（不注册模型工具、不占用斜杠命令、不插入前端插槽）。它只读订阅 `session/event`、`session/flush` 与
> L60: - **双栈标准导出**：原生支持 OTLP/HTTP JSON（`/v1/traces` 与 `/v1/metrics`）及 Langfuse Ingestion API，可单开或双开，零原生二进制依赖。
> L111: - **DeepSeek Harness**：`>=0.4.0-alpha.1 <0.5.0-0`（适配 V4 会话格式与 `role: 'tool'` 消息结构）。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-observe 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-10", "2026-12-28"]
    y-axis "stars" 17 --> 23
    line [18, 19, 21, 22]
```

2026-11-29 18 → 2026-12-28 22（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `072a7c92a006` · [字段定义](../../DATASET.md)*
