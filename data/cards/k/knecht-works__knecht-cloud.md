# knecht-works/knecht-cloud

⭐ 56 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/knecht-works/knecht-cloud) · [官网](https://knecht.works) · 组织维护

**自托管的 AI 代理平台：在沙箱中自动复现并修复 DDEV 项目的 bug**

面向开发团队的自动化工具：将用户的 DDEV 项目在隔离容器中启动，让 AI 代理在其中复现 bug、修改代码并自行验证修复结果，最终以 pull request 连同预览环境 URL 的形式交付。提供可配置的 workflow 管道、以 GitHub App 形式接入的 GitHub 集成、基于 Nuxt 的 dashboard。自托管于自有服务器，要求专用 Linux 主机、Docker 28+ 与独立域名，安装脚本通过 docker compose 部署并经 Caddy 提供 TLS。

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

- AI 代理自主完成复现、修复与验证三步
- 每次运行启动独立的 ddev 项目容器、网络与数据库
- 以 GitHub App 接入，修复以 pull request 交付并附预览环境 URL
- 发布经 CI 构建到 ghcr.io，dashboard 内提供更新按钮

## 适用场景

- 报告 bug 后由代理自动产出修复 PR
- 为每次修复运行生成独立的预览环境供检查
- 在自己的服务器上托管并掌控全部数据

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: Knecht boots your DDEV projects in an isolated sandbox and sends an AI agent
> L24: 2. **Reproduce** - the AI agent steps into the sandbox and recreates the failure.
> L32: - **AI agent** - reproduces, fixes, and validates bugs on its own.

## 星数曲线

```mermaid
xychart-beta
    title "knecht-works/knecht-cloud 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-22", "2026-12-28", "2027-01-01"]
    y-axis "stars" 55 --> 59
    line [57, 58, 57, 56, 57, 58, 57, 56, 56]
```

2026-12-03 57 → 2027-01-01 56（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e54d57515555` · [字段定义](../../DATASET.md)*
