# Lethe044/hermes-incident-commander

⭐ 76 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Lethe044/hermes-incident-commander) · [官网](https://lethe044.github.io/hermes-incident-commander/) · 个人维护

**Linux 主机/容器事故看门狗：检测故障并用 Claude 生成诊断与告警**

面向 Linux 主机与容器的 observe-first 事件看门狗：轮询 CPU/内存/文件系统/systemd 服务/HTTP-TLS-DNS 检查与 cgroup 容器指标，检测到异常后调用 Claude 生成含严重度、类别、根因与建议动作的诊断（无 API key 或 API 不可用时回退到规则诊断），并经 Slack/Discord/Teams/PagerDuty/webhook 按严重度路由告警。自动修复默认关闭且限于白名单，支持 --dry-run；事件写入 Markdown 报告与 SQLite 索引，导出 Prometheus 指标。模型不获得 shell 访问。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Claude 分诊生成严重度/类别/根因/建议动作，无 key 时规则回退
- 磁盘写满预测（如 /var 约 9 小时后满）与可学习阈值
- 自动修复默认关闭、限 allow-list，--dry-run 预演
- 事件 Markdown 报告 + SQLite 全文检索 + Prometheus/Grafana 仪表盘

## 适用场景

- 深夜告警时自动获得书面根因诊断而非仅阈值红线
- 给 systemd 服务、证书过期、磁盘空间设置无人值守监控
- 在白名单约束下对故障做安全的自动化初步处置
- 为 on-call 团队提供事件历史、周报与恢复时长统计

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16:  An observe-first incident watchdog for Linux hosts and containers.
> L50: - Rule-based fallback when there's no API key or the API is down
> L51: - Auto-remediation is **off by default** and limited to an allow-list

## 星数曲线

```mermaid
xychart-beta
    title "Lethe044/hermes-incident-commander 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-23", "2026-12-04", "2026-12-18"]
    y-axis "stars" 74 --> 78
    line [75, 76, 77, 76, 76]
```

2026-11-19 75 → 2026-12-18 76（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `dc6ae78a884b` · [字段定义](../../DATASET.md)*
