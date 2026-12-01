# mahimailabs/voicegateway

⭐ 60 · TypeScript · NOASSERTION · 推送 2026-11-16 · [GitHub](https://github.com/mahimailabs/voicegateway) · [官网](https://voicegateway.dev) · 组织维护

**LiveKit 语音 Agent 的容量测试与通话画像仪表盘**

面向 LiveKit 语音 Agent 的自托管观测工具：容量测试按 1/2/4 直到上限并发拨打真实电话，测出 Agent 能承载的路数、停止原因与 p95 答应时间，输出 HTML/Markdown/JSON 报告；通话画像把转录、每轮计时、span 及 SIP/媒体服务器/egress/worker 指标聚合成单视图定位瓶颈。测试电话会消耗用户自己的 STT/模型/语音供应商费用。组件为一个 Go 二进制加 Redis、Postgres、ClickHouse 与 S3，共六个服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 容量测试：逐步加压到 --max 并发，产出可分享的报告
- 通话画像：每轮分阶段计时（STT、模型首 token、语音首音频），不叠加重叠阶段
- 覆盖 LiveKit 各层：媒体服务器、SIP 中继、egress、agent worker
- 提供 Python SDK、项目 API key 与面向编码 agent 的 MCP 服务器

## 适用场景

- 上线前测出语音 Agent 单机能承载多少并发通话
- 排查某通电话在哪一层变慢或出错
- 团队共享的通话质检与问题跟踪视图

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L4:  The open-source capacity test and call profiler for LiveKit voice agents.
> L45: VoiceGateway profiles **LiveKit voice calls from the phone line to the model**. Every call gets one view: the trans
> L59: - **For your team and tools:** organisations, roles and invites, Google, GitHub or Auth0 sign-in, project API keys,

## 星数曲线

```mermaid
xychart-beta
    title "mahimailabs/voicegateway 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-29", "2026-12-01"]
    y-axis "stars" 53 --> 61
    line [54, 56, 58, 59, 60, 60]
```

2026-10-29 54 → 2026-12-01 60（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `c5c350237dea` · [字段定义](../../DATASET.md)*
