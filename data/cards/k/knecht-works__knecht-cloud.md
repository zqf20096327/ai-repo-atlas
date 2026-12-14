# knecht-works/knecht-cloud

⭐ 58 · TypeScript · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/knecht-works/knecht-cloud) · [官网](https://knecht.works) · 组织维护

**自托管平台：AI 代理在沙箱中复现、修复并验证 DDEV 项目 bug**

面向开发团队的 bug 自动修复平台：接收 bug 报告后，在隔离容器中启动 DDEV 项目沙箱，AI 代理进入沙箱复现故障、修改代码并自行验证修复结果，最终以 pull request 和预览环境的形式交付。以 GitHub App 形式集成，提供可配置的 workflow 流水线与 Nuxt 构建的 dashboard。要求专用 Linux 主机（Mac 需经 Lima VM），通过 shell 安装脚本部署，数据自托管于用户服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 代理自主完成复现→修复→验证的闭环流程
- 每次运行启动独立容器、网络与数据库的隔离沙箱
- GitHub App 集成，修复以 pull request 交付并附带预览环境 URL
- 通过安装脚本一键部署，含 Caddy TLS 与 docker compose

## 适用场景

- 让代理自动复现并修复仓库中的 bug 报告
- 团队自托管维护自有代码数据的自动化修复流水线
- 通过预览环境检查代理产出的修复结果

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: Knecht boots your DDEV projects in an isolated sandbox and sends an AI agent
> L24: 2. **Reproduce** - the AI agent steps into the sandbox and recreates the failure.
> L32: - **AI agent** - reproduces, fixes, and validates bugs on its own.

## 星数曲线

```mermaid
xychart-beta
    title "knecht-works/knecht-cloud 星数(近 14 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 43 --> 59
    line [44, 49, 53, 55, 56, 54, 56, 57, 58, 57, 56, 57, 58, 58]
```

2026-11-15 44 → 2026-12-14 58（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `df8e873f3f56` · [字段定义](../../DATASET.md)*
