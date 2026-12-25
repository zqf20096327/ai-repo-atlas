# prajapatinikhil598-hub/incident-brain

⭐ 3 · Python · 推送 2026-12-17 · [GitHub](https://github.com/prajapatinikhil598-hub/incident-brain) · 个人维护

**面向 SRE 的自学习事件响应作战室，带记忆回溯**

为 HackwithHyderabad 4.0 构建的事件分诊与 SRE 应急响应系统：以 Hindsight 四网络记忆（World/Experience/Observation/Mental Model）+ PostgreSQL pgvector 持久化实现跨事件知识留存，用 6 状态确定性生命周期推进事件的摄入、脱敏、分诊到人工确认执行（HITL）。内置两遍 Memory Defense 做密钥/PII 脱敏与提示注入拦截，Groq→Gemini 免费额度 LLM 级联，提供 20 事件评测基准、Loghub 日志回放与实时 webhook 接入。部署方式为 Docker Compose 或本地分别启动 FastAPI 后端与 Next.js 前端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Hindsight 四网络记忆 + TEMPR 四通道检索，跨服务知识迁移（INC-19→INC-20）
- 两遍 Memory Defense：密钥/PII 脱敏与 OWASP 提示注入拦截，PostgreSQL 原生 RLS 多租户隔离
- 分级爆炸半径护栏：只读白名单、可逆回滚需 HITL、破坏性操作阻断
- Groq→Gemini 免费额度级联与离线确定性兜底，附 20 事件对比评测基线

## 适用场景

- 接入 PagerDuty/Alertmanager/GitHub webhook 做实时事件分诊
- 用历史事件库训练团队复盘，消除重复故障的排查成本
- 对 Loghub BGL/OpenStack/HDFS 日志做异常窗口回放演练
- 在 Band AI Desktop 中以多 agent 战情室形式协同处置事件

## 场景标签

`多智能体` `模型评测` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: **IncidentBrain** is a deterministic, self-learning AI Incident Response & SRE Triage war room built for **HackwithH
> L24: 1. **6-State Deterministic Lifecycle**
> L36:  - Live ingestion webhooks (`/api/v1/webhooks/{pagerduty,alertmanager,github}`), `DiagnosticAdapter` (`LiveConnecto

## 星数曲线

```mermaid
xychart-beta
    title "prajapatinikhil598-hub/incident-brain 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d5191a049365` · [字段定义](../../DATASET.md)*
