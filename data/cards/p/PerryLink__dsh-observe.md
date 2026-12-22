# PerryLink/dsh-observe

⭐ 21 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/PerryLink/dsh-observe) · [官网](https://www.npmjs.com/package/dsh-observe) · 个人维护 · 中文 README

**DeepSeek Harness 的 OTLP/Langfuse 可观测性导出插件**

面向 DeepSeek Harness 的社区插件，将 session/event 流翻译为标准可观测协议：一个 turn 一条 trace，step、工具调用与 LLM 生成各为一个 span，token 与 USD 成本为累计指标。导出前先做键名脱敏、内置密钥模式匹配与字符截断；发送为异步批量，失败走指数退避重试并落入有界持久离线缓冲。OTLP 与 Langfuse 两个后端可选其一或同接，默认关闭、显式配置才采集。插件不注册模型工具与用户命令，行为全部由配置决定，仅注入一个服务键并监听三个 session 事件。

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

- turn/step/tool/LLM 四类 span 与 token、成本指标导出
- 入队前三层脱敏：键名、内置密钥模式、字符预算截断
- 异步批量 + 有界持久离线缓冲 + 确定性指数退避重试
- 默认关闭，OTLP 与 Langfuse 后端可独立启停

## 适用场景

- 把 DeepSeek Harness 会话以标准 OTLP trace 接入现有可观测后端
- 在 Langfuse 中查看会话的 turn 瀑布与 token/成本指标
- 对 prompt/completion 外发有脱敏与默认不采集要求的团队
- 网络不稳定环境下不丢失观测数据（离线缓冲）

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L9: 面向 DeepSeek Harness 的可观测性导出器：turn/step/工具调用/LLM 生成 span，token 与 USD 成本指标，异步批量、有界离线缓冲、指数退避重试；OTLP 与 Langfuse 接其一或两个都接
> L110: 本插件**不注册任何模型工具**，也不注册用户可见命令——它是后台导出器。它只有三类表面：
> L266: |模型|与模型无关：它导出 session/event 流，自身不调用任何模型|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-observe 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-02", "2026-12-10", "2026-12-22"]
    y-axis "stars" 16 --> 22
    line [17, 18, 19, 21, 21]
```

2026-11-23 17 → 2026-12-22 21（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `9cf7ba55bf31` · [字段定义](../../DATASET.md)*
