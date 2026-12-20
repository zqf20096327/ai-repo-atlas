# PerryLink/dsh-observe

⭐ 21 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/PerryLink/dsh-observe) · [官网](https://www.npmjs.com/package/dsh-observe) · 个人维护 · 中文 README

**给 DeepSeek Harness 用户把会话导出为 OTLP/Langfuse 观测**

面向 DeepSeek Harness 的社区可观测性插件：将 session/event 流翻译为标准协议，一个 turn 一条 trace，step、工具调用与 LLM 生成各为一个 span，输出 token 计数与 USD 成本指标。正文采集前经三层脱敏（键名脱敏、内置密钥模式、字符预算截断），默认 prompt/completion 不外发。发送为异步批量，带指数退避重试与有界持久离线缓冲，默认总开关关闭。后端支持 OTLP 与 Langfuse 二选一或同时。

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

- turn/step/工具/LLM 四类 span 与 token、USD 成本指标
- 入队前完成键名脱敏、密钥模式与截断，PII 不在内置覆盖需配合 dsh-mask
- 异步批量、指数退避重试与 10000 条上限的持久离线缓冲
- 默认关闭，需显式 enabled 并至少配置一个后端

## 适用场景

- 查看 DeepSeek Harness 会话中每次工具调用与 LLM 生成的耗时与 token 成本
- 把 agent 会话 trace 汇入自建 OpenTelemetry 后端
- 在不外发对话原文的前提下统计成本指标

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L9: 面向 DeepSeek Harness 的可观测性导出器：turn/step/工具调用/LLM 生成 span，token 与 USD 成本指标，异步批量、有界离线缓冲、指数退避重试；OTLP 与 Langfuse 接其一或两个都接
> L46: `dsh-observe` 把 harness 的 `session/event` 流翻译成标准可观测协议：一个 turn 一条 trace，step、工具调用与 LLM 生成各是一个 span，token 与成本是累计指标，pr
> L266: |模型|与模型无关：它导出 session/event 流，自身不调用任何模型|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-observe 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-12-02", "2026-12-10", "2026-12-20"]
    y-axis "stars" 15 --> 22
    line [16, 17, 18, 19, 21, 21]
```

2026-11-21 16 → 2026-12-20 21（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d5a95c941479` · [字段定义](../../DATASET.md)*
