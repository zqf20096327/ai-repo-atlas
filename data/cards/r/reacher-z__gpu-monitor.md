# reacher-z/gpu-monitor

⭐ 21 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/reacher-z/gpu-monitor) · [官网](https://reacher-z.github.io/gpu-monitor/) · 个人维护 · 中文 README

**给 ML 工程师的 GPU 崩溃/过热多渠道告警监控脚本**

单文件 Python 工具，轮询 NVIDIA GPU 状态并在异常时向 Slack/Discord/Telegram 等内置的 20 个渠道发送告警；检测训练崩溃（GPU 突然闲置）、过热、显存泄漏、OOM 前兆、ECC 错误、风扇故障、GPU 数量减少等状况。零第三方依赖（仅标准库），支持 Prometheus /metrics、InfluxDB/Datadog/OTLP 导出、systemd 后台运行、Kubernetes DaemonSet 部署与 GitHub Pages 多机状态页。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件、仅标准库、零第三方依赖
- 20 个内置通知渠道（含企业微信/飞书/钉钉/Bark），另有 Apprise 扩展 80+ 渠道
- 检测崩溃、空闲、温度、显存泄漏、OOM、ECC、风扇、PCIe 掉卡等 11 类状况
- 支持 systemd、Kubernetes DaemonSet、Prometheus/Grafana 集成部署

## 适用场景

- 深夜训练任务崩溃时通过 Slack/Telegram 即时收到告警
- 长时间训练中监控显存泄漏与 OOM 前兆
- 多台 GPU 机器统一监控并聚合到状态页
- 接入 Prometheus/Grafana 监控栈与 Alertmanager 告警路由

## 场景标签

 · 领域:MLOps/监控告警

## 证据(README 行号)

> L1: # gpu-monitor — GPU crash and OOM alerting, zero dependencies
> L14: **One Python file. Zero dependencies. 20 notification channels.**
> L180: gpu-monitor fills a gap that existing tools don't: **unattended background monitoring with instant multi-channel a

## 星数曲线

```mermaid
xychart-beta
    title "reacher-z/gpu-monitor 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-16", "2026-12-20", "2026-12-27", "2026-12-31"]
    y-axis "stars" 19 --> 34
    line [33, 21, 20, 21, 21]
```

2026-12-01 33 → 2026-12-31 21（-12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `52078ad72c4c` · [字段定义](../../DATASET.md)*
