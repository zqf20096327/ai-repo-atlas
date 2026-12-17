# openai/fence

⭐ 193 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/openai/fence) · 组织维护

**给 GitHub Actions 加出口过滤与 runner 锁定的安全 Action**

一个 GitHub Action，用作 GitHub 托管 Linux runner 的出口过滤与锁定：默认阻断未允许的出站连接、关闭免密 sudo、关闭 Docker 访问，并在 job 摘要与日志中报告网络活动。支持 allowlist（域名/IP/端口/协议/CIDR/通配符，上限 64 条）、audit 模式先行观察、Artifacts/Pages 存储端点放行选项。仅支持 GitHub 托管 x64 runner（ubuntu-24.04/26.04/latest），要求运行在经审核的 Azure 或 AWS 宿主上，GCP 等平台会中止；README 说明其并非完整沙箱。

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
- audit 模式先行观察并自动建议 allowlist 条目
- job 结束输出网络活动报告（表格与 FENCE_REPORT_JSON）
- hostnames 后台刷新 DNS 并在返回新地址前校验防火墙规则

## 适用场景

- CI 工作流中防止后续步骤把数据发往未知目的地
- 先跑 audit 模式摸清依赖再收紧为 block 模式
- 供应链安全场景下锁定 GitHub 托管 runner

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L12: A GitHub Action for egress filtering and runner lockdown.
> L29: By default, Fence:
> L126: - Supported runners must run on a reviewed Azure or AWS host. An Ubuntu label does not identify the cloud. Fence s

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8c371bcce7d9` · [字段定义](../../DATASET.md)*
