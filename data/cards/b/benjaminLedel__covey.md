# benjaminLedel/covey

⭐ 13 · Go · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/benjaminLedel/covey) · [官网](https://covey.work) · 个人维护

**给企业自托管运行 AI agent 的平台：身份、沙箱与护栏**

自托管平台，在企业内运行 Claude Code 与 Codex 等 agent：每个 agent 拥有独立容器沙箱、独立凭据与待办队列，护栏与审批集中在模型运行时之外强制执行，密钥按次中介且短时效。控制平面为单个 Go 二进制，状态存于 PostgreSQL（含 pgvector 记忆），数据平面为每个活跃 agent 一个隔离容器。通过 webhook、定时或人工唤醒，提供录屏、按 agent 计费与一键停机。需 Docker 与带 pgvector 的 PostgreSQL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每 agent 独立沙箱容器、持久 home 目录与凭据
- 集中式护栏与审批，运行时外 fail-closed
- 密钥中介：按次授权、短时效、不进入沙箱
- 可插拔引擎（Claude Code、Codex、SevenCode、Seven AI）与插件化目标系统

## 适用场景

- 让 agent 接管工单队列，能答的自动答复、其余升级
- agent 认领 Jira/GitLab issue 并提交 merge request
- 企业集中管控 agent 权限、审批与成本上限

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **The IT and HR department for AI agents.**
> L51: The platform, not the prompt, decides what an agent may reach:
> L60: |⚙️ **Swappable engines**|Claude Code, Codex, SevenCode and Seven AI behind one daemon protocol, chosen per agent.|

## 星数曲线

```mermaid
xychart-beta
    title "benjaminLedel/covey 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-07", "2026-12-25", "2026-12-30"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-01 10 → 2026-12-30 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a6b77a45ea6a` · [字段定义](../../DATASET.md)*
