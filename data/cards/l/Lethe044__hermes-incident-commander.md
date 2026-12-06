# Lethe044/hermes-incident-commander

⭐ 76 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Lethe044/hermes-incident-commander) · 个人维护

**给 SRE/运维的自主事故检测、诊断与自愈 agent**

面向生产基础设施运维的自主 SRE agent：监视 CPU/内存/磁盘与 systemd 服务，检测异常后按 P0-P3 分级，跨多维度并行诊断并给出根因推理，可（经允许清单授权后）自动执行修复并验证，生成事后报告。独立 watchdog 模式仅需 Anthropic API key，无需 Hermes 框架即可在 Linux 主机运行；无 API key 时回退为规则诊断。支持通知路由、静默窗口、Prometheus/Grafana 指标、SQLite 事件索引与离线 HTML 仪表盘，默认仅观察模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 事故检测→分级→诊断→自愈→验证→事后报告的完整流程
- standalone watchdog 仅需 Anthropic API key，无 key 时回退规则诊断
- opt-in 安全自动修复，配 SAFETY.md 威胁模型与 --dry-run 预览
- 支持 PagerDuty/Slack/Teams/Discord/webhook 通知与静默窗口、心跳开关

## 适用场景

- 自动值守生产主机，降低 P0 事故的 MTTR
- 夜间无人值守时自动诊断并通知基础设施异常
- 把事故历史索引进 SQLite，供事后复盘与周报检索

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: > **An autonomous SRE agent that detects, diagnoses, and heals production infrastructure - then learns from every i
> L14: watchdog** that runs on any real Linux host with nothing but an Anthropic API key -

## 星数曲线

```mermaid
xychart-beta
    title "Lethe044/hermes-incident-commander 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-21", "2026-11-23", "2026-12-04", "2026-12-06"]
    y-axis "stars" 71 --> 78
    line [72, 75, 76, 77, 76, 76]
```

2026-11-06 72 → 2026-12-06 76（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `23ae0f2dcc15` · [字段定义](../../DATASET.md)*
