# n1majne3/CyberPenda

⭐ 54 · Go · MIT · 推送 2026-12-05 · [GitHub](https://github.com/n1majne3/CyberPenda) · [官网](https://cyberpenda-demo.vercel.app) · 个人维护

**本地优先的授权渗透测试 agent 工作区：红队可用**

面向授权渗透测试场景的本地 agent 平台，由 Go 守护进程（pentestd，SQLite 存储 + Runtime Harness）、React 仪表盘和 Codex / Claude Code / Pi 三种运行时插件组成。核心机制包括项目范围控制、审批流程、Goal/Step/Fact Blackboard 状态板，以及默认在沙箱容器（Docker/Podman）中执行工具而非经守护进程代理；宿主 runner 需显式启用。数据默认留在本机。README 提供 make dev、make build、Docker Compose 三种运行路径，并列出 TSecBench v1 榜单成绩与 Hosted 评测镜像构建方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Go 守护进程 + React 仪表盘 + 可插拔运行时（Codex/Claude Code/Pi）的架构
- 项目范围（scope）与审批（approvals）作为一等概念，沙箱 runner 默认隔离工具执行
- Goal/Step/Fact Blackboard 状态板与持久化 Receipts
- 提供 TSecBench Hosted Mode 镜像与多模型槽位（Pi 附加模型 1-3）配置

## 适用场景

- 红队/AppSec 工程师在本机管理有范围约束的渗透测试会话
- 团队已有 Codex/Claude Code/Pi 使用习惯，需要可审计的测试工作区
- 不希望把目标凭据和浏览器会话发送到云端 agent 浏览器的场景
- 以 Docker Compose 部署带鉴权的本地控制平面

## 场景标签

`编码 Agent` `网络安全` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L5: **Local-first pentest agent** for **authorized** testing: a Go control plane, React dashboard, and Codex / Claude Co
> L28: - Teams already using **Codex, Claude Code, or Pi** and needing scoped pentest sessions
> L44: |`pentestd`|Local HTTP daemon: SQLite store, Runtime Harness, FGS receiver, embedded UI|

## 星数曲线

```mermaid
xychart-beta
    title "n1majne3/CyberPenda 星数(近 9 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-12", "2026-11-23", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 24 --> 56
    line [26, 31, 32, 33, 43, 50, 53, 54, 54]
```

2026-11-06 26 → 2026-12-06 54（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `71ee174f3624` · [字段定义](../../DATASET.md)*
