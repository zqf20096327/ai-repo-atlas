# akmatori/akmatori

⭐ 63 · Go · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/akmatori/akmatori) · [官网](https://akmatori.com) · 组织维护

**自托管 AIOps 平台：用 LLM agent 替 SRE 调查告警与修复**

面向 SRE 团队的自托管事故管理平台：通过 webhook 接入 Alertmanager、PagerDuty、Grafana、Datadog、Zabbix 及 Slack 频道的告警，为每条告警启动完整 LLM agent 会话，经由网关工具（SSH、Kubernetes、监控查询）调查基础设施，并结合 runbook 搜索与跨事故记忆给出根因；高风险修复动作以提案形式等待用户在 UI 或 Slack 中批准后执行。部署走 GHCR 预构建镜像的 Docker Compose 或 Helm chart，支持企业代理环境。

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

- 多 LLM 接入：OpenAI、Anthropic、Google、OpenRouter 及任意 OpenAI 兼容本地端点
- 多源告警接入与 Slack 频道监控
- 审批门控修复：风险操作先成提案再执行
- 连接器体系统一管理工具、webhook、消息渠道与自定义 MCP 服务器

## 适用场景

- 告警触发后自动调查并定位根因，结果回传仪表盘与 Slack
- 通过只读 SSH 与命令白名单安全地让 agent 排查主机
- 用 Cron 定时跑周期性巡检调查并推送到频道
- 合并前让 agent 审查基础设施变更的 pull request

## 场景标签

`工作流自动化` `代码审查` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Self-hosted, AI-powered AIOps platform for SRE teams.**
> L5: Ingests alerts from your monitoring stack, investigates them with LLM agents that reach your
> L25: 2. **An agent investigates** — a full LLM agent session queries your infrastructure through gateway tools (SSH, Kub

## 星数曲线

```mermaid
xychart-beta
    title "akmatori/akmatori 星数(近 16 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07"]
    y-axis "stars" 43 --> 64
    line [44, 47, 50, 51, 52, 53, 55, 54, 55, 56, 57, 58, 60, 61, 63, 63]
```

2026-11-07 44 → 2026-12-07 63（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c0ace820baf2` · [字段定义](../../DATASET.md)*
