# PerryLink/dsh-observe

⭐ 21 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/PerryLink/dsh-observe) · [官网](https://www.npmjs.com/package/dsh-observe) · 组织维护 · 中文 README

**给 DeepSeek Harness 加可观测性：导出 OTLP/Langfuse 遥测**

面向 DeepSeek Harness 的纯后台服务型可观测性导出插件，只读订阅会话生命周期事件，将 Agent 会话转译为标准 OpenTelemetry traces/metrics 与 Langfuse observations。构建 turn→step→tool/llm 嵌套调用树并输出 token、上下文占用与按自定义单价表计算的费用指标；导出前经三层脱敏与长度截断，采用异步批处理、本地有界离线缓冲（默认 10000 条）与指数退避重试。插件默认关闭，需显式启用；纯 JavaScript 实现，零原生二进制依赖，属社区插件、与 DeepSeek 官方无关。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双栈导出：OTLP/HTTP JSON 与 Langfuse Ingestion API，可单开或双开
- 入队前三层脱敏：敏感键名打码、凭据正则清洗、字段截断
- 异步批处理 + 有界离线缓冲（默认 10000 条）+ 指数退避重试
- 48 项配置参数，prompt/reasoning 采集默认关闭

## 适用场景

- 把 DeepSeek Harness 的 Agent 会话接入 Jaeger/Grafana Tempo 观测
- 将 LLM 调用 trace 与 token 费用指标导入 Langfuse 分析
- 后端监控服务不稳定时依赖本地缓冲保证遥测不丢

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L24: `dsh-observe` 是面向 DeepSeek Harness 的纯后台服务型可观测性导出插件（不注册模型工具、不占用斜杠命令、不插入前端插槽）。它只读订阅 `session/event`、`session/flush` 与
> L58: - **双栈标准导出**：原生支持 OTLP/HTTP JSON（`/v1/traces` 与 `/v1/metrics`）及 Langfuse Ingestion API，可单开或双开，零原生二进制依赖。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-observe 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-02", "2026-12-10", "2026-12-25"]
    y-axis "stars" 17 --> 22
    line [18, 19, 21, 21]
```

2026-11-26 18 → 2026-12-25 21（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `9536dcaaa293` · [字段定义](../../DATASET.md)*
