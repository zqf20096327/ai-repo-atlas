# n1majne3/CyberPenda

⭐ 69 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/n1majne3/CyberPenda) · [官网](https://cyberpenda-demo.vercel.app) · 个人维护 · 中文 README

**自托管渗透测试 Agent：Go 控制面+仪表盘+多运行时**

面向授权测试的自托管 pentest agent，由三部分组成：Go 控制面守护进程 pentestd（SQLite 存储、Runtime Harness、嵌入式 UI）、React 仪表盘、以及 Codex / Claude Code / Pi 三种运行时插件适配器。项目范围（scope）、审批（approvals）、Goal/Step/Fact Blackboard 为一等概念；工具在沙箱运行器（Docker/Podman）内执行，默认数据留在本机。提供 make build 源码构建与 Docker Compose 部署，另含 TSecBench Hosted Mode 评测镜像构建流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种运行时插件适配（Codex、Claude Code、Pi），工具在沙箱内执行而非经守护进程代理
- 项目范围、审批、Host runner 显式启用等安全控制为一等产品概念
- Goal/Step/Fact Blackboard 与带持久 Receipts 的 Runtime Outbox
- 提供 TSecBench Hosted 评测镜像的构建与冒烟流程

## 适用场景

- 为红队/AppSec 工程师搭建本机 Agent 测试工作区并沉淀发现结果
- 团队已有 Codex/Claude Code/Pi 使用习惯，需要带范围管控的渗透测试会话
- 不希望把目标凭据与浏览器会话发送给云端 Agent 的场景

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: **Self-hosted pentest agent** for **authorized** testing: a Go control plane, React dashboard, and Codex / Claude Co
> L44: |`pentestd`|Local HTTP daemon: SQLite store, Runtime Harness, FGS receiver, embedded UI|
> L50: |Runtime plugins|Declarative adapters (Codex, Claude Code, Pi, fake)|

## 星数曲线

```mermaid
xychart-beta
    title "n1majne3/CyberPenda 星数(近 16 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-21", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 30 --> 72
    line [33, 43, 50, 53, 54, 55, 59, 60, 61, 63, 65, 66, 67, 68, 69, 69]
```

2026-11-30 33 → 2026-12-29 69（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7dc5002a48cb` · [字段定义](../../DATASET.md)*
