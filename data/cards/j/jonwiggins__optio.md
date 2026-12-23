# jonwiggins/optio

⭐ 1,163 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/jonwiggins/optio) · [官网](https://optio.host/) · 个人维护

**AI agent 集群的自托管工作流编排平台**

自托管的 agent 工作流编排层：将 issue 转为 PR、跟踪 CI 与审查变更，在 Kubernetes 或自有机器上运行编码 agent、自动化任务与交互式会话。提供 15 种触发方式（手动、定时、webhook、GitHub/Linear/PagerDuty 等事件）、多种 agent 运行时选择、持久化 agent 与 agent 间消息 API。以 git clone + 本地 Kubernetes 脚本部署，生产环境用 Helm chart。自带 iOS/Android 原生客户端，会话共享链接可设过期与撤销。自托管不含模型服务本身。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 种触发类型（手动/定时/webhook/GitHub/Slack/PagerDuty 等）
- 支持 Claude Code、Codex、Copilot、Gemini、Cursor 等多种 agent 运行时
- Kubernetes worktree 执行与 Optio Local 机器配对两种运行方式
- Helm 部署支持托管 PostgreSQL/Redis 与副本伸缩

## 适用场景

- 把 issue 自动流转成 PR 并跟踪 CI 与审查
- 定时运行依赖更新与日报任务
- 接收 PagerDuty/Sentry 告警后由 agent 排查故障
- 通过 Slack 处理工程问题与支持升级

## 场景标签

`工作流自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L4:  Build a self-hosted AI software factory with Optio. Turn issues into pull requests, track CI checks and review chan
> L104: Optio is the orchestration layer you host. Agents still communicate with the model providers and external tools yo

## 星数曲线

```mermaid
xychart-beta
    title "jonwiggins/optio 星数(近 25 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1107 --> 1168
    line [1112, 1114, 1117, 1118, 1121, 1123, 1128, 1129, 1133, 1132, 1138, 1142, 1143, 1145, 1147, 1149, 1150, 1151, 1153, 1154, 1158, 1160, 1161, 1162, 1163]
```

2026-11-24 1,112 → 2026-12-23 1,163（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `364cfc0a4a96` · [字段定义](../../DATASET.md)*
