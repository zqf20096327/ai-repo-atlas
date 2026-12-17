# openai/fence

⭐ 193 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/openai/fence) · 组织维护

**为 GitHub Actions 提供 egress 过滤与 runner 锁定的 Action**

一个 GitHub Action，在 GitHub 托管的 Linux x64 runner（ubuntu-24.04/26.04/latest）上提供出口流量过滤与 runner 锁定。默认阻止出站连接、关闭免密 sudo、禁用 Docker，并在任务摘要与日志中报告网络活动；可通过 allowlist 按主机名放行目标（支持 IPv6、自定义端口、TCP/UDP、CIDR、通配符，上限 64 条）。提供 audit 模式用于观察本会阻止的内容并生成建议的 allowlist 条目。使用时需以完整 commit SHA 固定版本，且仅支持经审核的 Azure/AWS 主机，GCP 不受支持，本身不构成完整沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认阻止出站连接、关闭免密 sudo 与 Docker 访问
- allowlist 支持主机名、IPv6、自定义端口、CIDR 与通配符（上限 64 条）
- audit 模式观察将被阻止的活动并生成 allowlist 建议
- 任务结束后输出网络活动报告（表格与 FENCE_REPORT_JSON）

## 适用场景

- 限制 CI workflow 中后续步骤向未知目的地外发数据
- 先用 audit 模式观察依赖再逐步收紧 allowlist
- 防止构建过程意外访问 EC2/Azure 元数据端点

## 场景标签

 · 领域:开发者工具/CI 安全

## 证据(README 行号)

> L12: A GitHub Action for egress filtering and runner lockdown.
> L18: Add Fence as the first step in a GitHub-hosted Linux job:
> L27: Copy the full commit SHA and version comment from the latest verified release. Fence supports GitHub-hosted x64 run

## 星数曲线

```mermaid
xychart-beta
    title "openai/fence 星数(近 14 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 174 --> 194
    line [175, 177, 180, 181, 184, 185, 186, 187, 188, 189, 192, 191, 193, 193]
```

2026-11-18 175 → 2026-12-17 193（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `9424adf8ad3a` · [字段定义](../../DATASET.md)*
