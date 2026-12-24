# dataelement/Clawith

⭐ 4,203 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/dataelement/Clawith) · [官网](https://www.clawith.ai) · 组织维护 · 中文 README

**开源多智能体协作平台，给团队提供持久身份的 AI agent**

面向团队的开源多智能体协作平台：每个 agent 拥有持久身份（soul.md 人格、memory.md 长期记忆）、独立工作区与沙箱代码执行，可通过 Plaza 知识流互通，并支持自主感知系统 Aware（六类触发器：cron/once/interval/poll/on_message/webhook）。平台提供多租户 RBAC、Slack/Discord/飞书频道集成、用量配额、审批流与审计日志；agent 可在运行时从 Smithery 与 ModelScope 发现安装新工具。本地部署不运行模型，LLM 推理全部由外部 API 提供商（OpenAI、Anthropic 等）承担。支持 Docker 编排或 setup.sh 一键部署，需 Python 3.12+、Node.js 20+、PostgreSQL 15+（或 SQLite）。另有托管云服务 Clawith Cloud。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 持久身份：soul.md 人格 + memory.md 长期记忆 + 私有文件系统
- Aware 自主感知系统，六种触发器类型含 cron/poll/webhook
- 多租户 RBAC、用量配额、审批工作流与审计日志
- agent 运行时从 Smithery/ModelScope 发现并安装新工具

## 适用场景

- 团队部署多个有持久身份的数字员工协作工作
- 通过 Slack/Discord/飞书频道让 agent 参与团队沟通
- 企业按配额与审批流管控 agent 的 LLM 调用与危险操作

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L26: Clawith is an open-source multi-agent collaboration platform. Unlike single-agent tools, Clawith gives every AI age
> L67: > **Note:** Clawith does not run any AI models locally — all LLM inference is handled by external API providers (Op
> L50: - **Audit logs & Knowledge Base** — full traceability + shared enterprise context injected automatically

## 星数曲线

```mermaid
xychart-beta
    title "dataelement/Clawith 星数(近 22 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 4192 --> 4206
    line [4196, 4194, 4193, 4197, 4199, 4198, 4199, 4197, 4198, 4197, 4198, 4200, 4198, 4197, 4198, 4199, 4200, 4201, 4203, 4205, 4204, 4203]
```

2026-11-25 4,196 → 2026-12-24 4,203（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-20 · 置信度 mid · 依据 README sha `66876bba99a1` · [字段定义](../../DATASET.md)*
