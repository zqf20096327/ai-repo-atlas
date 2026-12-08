# openai/fence

⭐ 188 · Rust · MIT · 推送 2026-12-07 · [GitHub](https://github.com/openai/fence) · 组织维护

**给 GitHub Actions CI 作业加出站过滤与运行器锁定的 Action**

openai/fence 是一个 GitHub Action，用作 GitHub 托管 Linux 运行器的出站流量过滤与运行器锁定：作为作业第一步运行，默认阻断非允许的出站连接、关闭免密 sudo、禁用 Docker，并在作业摘要与日志中报告网络活动。支持 allowlist 语法（主机名/IP/端口/协议/CIDR/通配符，上限 64 条）、audit 模式（仅报告不阻断，用于生成 allowlist）、GitHub Artifacts/Pages 存储端点放行开关，以及 Azure/AWS 平台特定元数据限制。仅支持 GitHub 托管 x64 ubuntu-24.04/26.04/latest 运行器，在无法识别的平台上拒绝启动；自述不是完整沙箱，保留 Docker 即可绕过网络规则。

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

- 默认阻断出站连接、关闭免密 sudo 与 Docker 访问
- audit 模式仅报告将阻断的内容，辅助构建 allowlist
- 作业摘要与 FENCE_REPORT_JSON 输出网络活动报告
- 支持主机名/IP/CIDR/通配符等 allowlist 格式与 IPv6

## 适用场景

- 限制 CI 作业的外联目的地，降低依赖投毒时的数据外传风险
- 先用 audit 模式摸清工作流所需网络再切换到 block 模式
- 需要上传 Artifacts/Pages 的作业按需放行存储端点

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L12: A GitHub Action for egress filtering and runner lockdown.
> L27: Copy the full commit SHA and version comment from the latest verified release. Fence supports GitHub-hosted x64 run
> L146: - **Supported runners** are GitHub-hosted x64 jobs using `ubuntu-24.04`, `ubuntu-26.04`, or `ubuntu-latest` on rev

## 星数曲线

```mermaid
xychart-beta
    title "openai/fence 星数(近 12 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-14", "2026-11-19", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 171 --> 189
    line [172, 174, 175, 177, 180, 181, 184, 185, 186, 187, 188, 188]
```

2026-11-08 172 → 2026-12-08 188（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `2d0e3cf614eb` · [字段定义](../../DATASET.md)*
