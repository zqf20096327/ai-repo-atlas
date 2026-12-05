# home-operations/kritika

⭐ 53 · Go · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/home-operations/kritika) · [官网](https://kritika.home-operations.com/) · 组织维护

**面向多代码托管平台的仓库感知 AI PR 审查机器人**

kritika 在 GitHub、Forgejo、GitLab 和 Gitea 上审查拉取请求，读取变更周边的仓库上下文与用户审查规则，发布更新摘要、行内发现与修复建议；支持在 PR 评论中 @ 机器人提问或请求复审，推送后自动更新审查结果。提供可选置信度评分与自动批准，附带 Web 面板展示审查、用量与成本，并通过只读 MCP 端点让编码代理读取审查结果。部署依赖 Kubernetes/Helm 与带 VectorChord 的 Postgres，项目处于活跃开发期，配置与 API 可能在版本间变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 GitHub、Forgejo、GitLab、Gitea 四个托管平台的 PR 审查
- 读取仓库上下文与自定义审查规则生成审查意见
- 提供 Web 面板展示审查记录、用量与成本
- 只读 MCP 端点供编码代理读取审查与发现

## 适用场景

- 为团队的拉取请求自动生成审查意见与修复建议
- 在 PR 评论中向机器人追问或请求复审
- 统计团队 AI 审查的用量与成本

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: kritika reviews pull requests on GitHub, Forgejo, GitLab and Gitea using the code around the change. It posts
> L23: - Reads repository context and your review rules.
> L31: - Kubernetes and Helm.

## 星数曲线

```mermaid
xychart-beta
    title "home-operations/kritika 星数(近 14 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 30 --> 55
    line [35, 32, 35, 37, 38, 39, 40, 41, 43, 44, 45, 48, 53, 53]
```

2026-11-02 35 → 2026-12-05 53（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `7e0de9382bca` · [字段定义](../../DATASET.md)*
