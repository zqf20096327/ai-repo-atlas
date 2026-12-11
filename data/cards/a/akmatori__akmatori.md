# akmatori/akmatori

⭐ 69 · Go · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/akmatori/akmatori) · [官网](https://akmatori.com) · 组织维护

**给 SRE 团队的自托管 AIOps 平台：LLM agent 调查告警并辅助修复**

自托管的 AI 驱动 AIOps 平台：从 Alertmanager、PagerDuty、Grafana、Datadog、Zabbix webhook 或 Slack 频道接入告警，为每条告警运行完整 LLM agent 会话，通过网关工具（SSH、Kubernetes、监控、数据库、Git 仓库、Google Drive 等）查询基础设施并检索 runbook 与跨事件记忆，风险操作以提案形式经 UI 或 Slack 审批后才执行，结果回写到仪表盘。部署方式为 Docker Compose 预构建镜像或 Helm chart，需配置 LLM API key；SSH 主机默认只读，可按连接器白名单允许特定命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多源告警接入：Alertmanager/PagerDuty/Grafana/Datadog/Zabbix webhook 及 Slack 频道监控
- 每条告警运行完整 agent 会话，通过 SSH/K8s/监控等网关工具查询基础设施
- 审批门控修复：风险操作先成提案，UI 或 Slack 批准后执行
- 支持 Cron 定时调查与 Agent Skills 开放规范

## 适用场景

- 生产环境 HTTP 502 等告警触发后自动调查根因
- 让 agent 在执行重启服务、reboot 等风险命令前先经人工审批
- 定时 Cron 任务巡检并把结果发到 Slack 频道
- 合并前让 agent 审查基础设施变更的 pull request

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Self-hosted, AI-powered AIOps platform for SRE teams.**
> L5: Ingests alerts from your monitoring stack, investigates them with LLM agents that reach your
> L6: infrastructure through real tools, and executes remediation behind approval gates.

## 星数曲线

```mermaid
xychart-beta
    title "akmatori/akmatori 星数(近 15 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-11"]
    y-axis "stars" 49 --> 70
    line [50, 51, 52, 53, 55, 54, 55, 56, 57, 58, 60, 61, 63, 69, 69]
```

2026-11-12 50 → 2026-12-11 69（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `c61d8fb0eade` · [字段定义](../../DATASET.md)*
