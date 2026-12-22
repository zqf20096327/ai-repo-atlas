# openai/fence

⭐ 195 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/openai/fence) · 组织维护

**GitHub Action：过滤 CI runner 出站流量并锁定运行环境**

Fence 是一个 GitHub Action，用于 GitHub 托管 Linux runner 的出站流量过滤与运行环境锁定。默认阻断未允许的出站连接、关闭免密 sudo 与 Docker 访问，并在 job summary 与日志中输出网络活动报告；支持 audit 模式先观察再生成 allowlist。支持 ubuntu-24.04/26.04 托管 x64 runner，仅限经审核的 Azure/AWS 主机，明确声明自身不是完整沙箱。通过在 workflow 中以 commit SHA 固定引用使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认阻断出站连接、关闭免密 sudo 与 Docker 访问
- audit 模式先观察网络活动并生成 allowlist 建议
- 支持 IPv6、自定义端口、TCP/UDP、CIDR 与主机名通配符（最多 64 条）
- job 结束后输出网络活动表与 FENCE_REPORT_JSON 报告

## 适用场景

- 在 GitHub Actions CI 中限制工作流的出站网络访问
- 先以 audit 模式观察 job 所需网络端点，再切换到 block 模式
- 降低构建流程中被后续步骤外传数据的风险

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L12: A GitHub Action for egress filtering and runner lockdown.
> L18: Add Fence as the first step in a GitHub-hosted Linux job:

## 星数曲线

```mermaid
xychart-beta
    title "openai/fence 星数(近 15 点)"
    x-axis ["2026-11-23", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 176 --> 196
    line [177, 180, 181, 184, 185, 186, 187, 188, 189, 192, 191, 193, 194, 195, 195]
```

2026-11-23 177 → 2026-12-22 195（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `55b1e65e3673` · [字段定义](../../DATASET.md)*
