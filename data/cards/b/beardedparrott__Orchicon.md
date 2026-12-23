# beardedparrott/Orchicon

⭐ 11 · Go · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/beardedparrott/Orchicon) · [官网](https://orchicon.dev) · 个人维护

**自主 AI 工作的编排运维平台：调度、遥测、恢复与治理**

将编排与执行分离的平台：控制平面管理项目、worker、调度、策略、遥测、恢复与治理，可插拔运行时负责实际执行。控制平面用 Go 编译为单一二进制，服务（PostgreSQL、NATS、Tempo/Loki/VictoriaMetrics）以用户级宿主进程运行，内置原生运行时引擎默认可用、无需额外安装，可选接入 OpenCode、Claude Code、Antigravity 等外部适配器。提供 web GUI、终端客户端与可选桌面客户端，安装支持 Linux/macOS 一行命令与 Windows 原生 PowerShell 脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编排与执行分离，运行时以 gRPC sidecar 适配器形式可插拔（内置原生引擎默认可用）
- 技术栈：Go 单二进制控制平面、PostgreSQL 16（RLS+事务性 outbox）、NATS JetStream、OpenTelemetry 遥测
- 策略用 Rego（Open Policy Agent）表达，提供 Ask Orchicon 权限模型
- 暂停/恢复保留检查点、worktree 与提交；支持按工作项关闭 MCP 服务器

## 适用场景

- 把多个自主 AI 工作项纳入统一调度、遥测与恢复管理
- 在同一平台切换 OpenCode/Claude Code/Antigravity 等运行时执行任务
- 对 AI 执行过程做策略治理与可观测性审计

## 场景标签

`编码 Agent` `LLM 可观测性` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L6: Orchicon separates **orchestration** from **execution**: it manages
> L38: - **Runtime adapters**: pluggable gRPC sidecars — a **built-in native engine runs by default and needs nothing inst

## 星数曲线

```mermaid
xychart-beta
    title "beardedparrott/Orchicon 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-23"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-16 10 → 2026-12-23 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `0de38a05fcbf` · [字段定义](../../DATASET.md)*
