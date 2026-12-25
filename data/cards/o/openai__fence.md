# openai/fence

⭐ 195 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/openai/fence) · 组织维护

**GitHub Action：CI 出口过滤与 runner 锁定**

以 GitHub Action 形式提供的出口过滤与 runner 锁定工具，用作 Linux 托管 job 的第一个步骤。默认阻止未在 allowlist 中的出站连接、关闭免密 sudo 与 Docker 访问，并在 job summary 与日志中输出网络活动报告。支持 audit 模式预演拦截结果以生成 allowlist，支持 IPv6、自定义端口、TCP/UDP、CIDR 与主机名通配符（上限 64 条）。仅支持 GitHub 托管的 Ubuntu x64 runner（Azure/AWS 主机），GCP 不支持；容器保留策略会降低隔离性。项目自述处于早期活跃开发阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 默认阻止未授权出站连接并关闭 sudo/Docker 访问
- audit 模式预演拦截并给出 allowlist 建议
- allowlist 支持 IPv6/端口/TCP/UDP/CIDR/主机名通配符
- job 结束输出网络活动表与 FENCE_REPORT_JSON

## 适用场景

- 为 GitHub Actions CI 工作流收紧出站网络
- 排查工作流实际需要的网络目标并生成 allowlist
- 降低供应链攻击中后继步骤外传数据的可能

## 场景标签

 · 领域:开发工具/安全

## 证据(README 行号)

> L12: A GitHub Action for egress filtering and runner lockdown.
> L31: - Blocks outbound connections unless the hosted runner needs them or you allow them.

## 星数曲线

```mermaid
xychart-beta
    title "openai/fence 星数(近 15 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-25"]
    y-axis "stars" 176 --> 196
    line [177, 180, 181, 184, 185, 186, 187, 188, 189, 192, 191, 193, 194, 195, 195]
```

2026-11-26 177 → 2026-12-25 195（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `6903f40f5cf4` · [字段定义](../../DATASET.md)*
