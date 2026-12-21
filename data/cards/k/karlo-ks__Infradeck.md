# karlo-ks/Infradeck

⭐ 204 · Python · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/karlo-ks/Infradeck) · 个人维护

**自托管 homelab 监控面板，可选 AI 代理诊断故障**

面向 homelab 的自托管监控：每台机器运行一个小型采集器，向单一面板上报主机与 Docker 指标，并在采集器本地执行 uptime 检查（HTTP/关键词/JSON/TCP/TLS/DNS/ICMP）。故障按持续越限合并为单一 incident，恢复后自动关闭。可选接入 Anthropic/OpenAI/Gemini API key，由 incident agent 对脱敏证据做诊断、提出修复建议并跟踪效果，但只读不执行命令。通过 Docker Compose 部署，AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 主机、容器指标与 uptime 检查聚合到单一面板
- 采集器无特权运行：不接触 Docker socket，仅经 VPN 上报，镜像签名且 digest 固定
- 可选 incident agent 对脱敏证据诊断并建议修复，仅读取不执行命令
- 支持双因子登录、角色权限与按模型定价的月度预算

## 适用场景

- 在自家服务器集群统一查看主机、容器与服务可用性
- 区分服务本身故障与网络路径故障
- 为告警事件获取 AI 诊断与修复建议

## 场景标签

 · 领域:运维/监控

## 证据(README 行号)

> L4:  Self-hosted monitoring for your homelab: every server, every container and every service you run, in one dashboard.
> L27: - **An optional AI incident agent that only reads.** It diagnoses warning and critical incidents from masked data a
> L35: - **Not for every platform.** Collectors run in Docker on Linux hosts.

## 星数曲线

```mermaid
xychart-beta
    title "karlo-ks/Infradeck 星数(近 18 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-21"]
    y-axis "stars" 159 --> 209
    line [163, 165, 170, 175, 180, 185, 189, 190, 192, 194, 195, 197, 201, 203, 202, 205, 204, 204]
```

2026-11-22 163 → 2026-12-21 204（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `6983684849f6` · [字段定义](../../DATASET.md)*
