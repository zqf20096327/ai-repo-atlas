# canyonroad/agentsh

⭐ 424 · Go · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/canyonroad/agentsh) · [官网](https://www.agentsh.org) · 个人维护

**为 AI agent 提供策略强制的 shell 执行网关与审计**

agentsh 是面向 AI agent 的执行层安全网关：拦截 agent 命令及其子进程树的文件、网络、进程、信号与 LLM API 活动，按声明的策略执行 allow/deny/approve/redirect 等决策，并输出结构化审计事件。核心机制包括 shell shim 劫持、seccomp/Landlock/FUSE/eBPF 等内核原语探测（agentsh detect）、PostgreSQL 代理与 MCP 工具白名单/限流。策略以 YAML 规则定义，支持 OIDC/API key 认证与 TOTP/WebAuthn 人工审批。Linux 提供完整强制执行，macOS 原生强制处于 Alpha，Windows 目前仅 WSL2 模式可用于生产。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 拦截子进程树的文件/网络/进程/信号活动并生成结构化审计事件
- redirect 决策可将错误命令替换为引导路径而非仅拒绝
- agentsh detect 探测宿主内核强制原语并生成适配配置
- MCP 工具白名单、版本钉扎（rug pull 检测）与跨服务器数据外泄检测

## 适用场景

- 让 coding agent 通过 agentsh exec 运行 shell 命令并保留完整审计
- 在容器/CI 中以 sidecar 方式为构建测试流程加策略与审批
- 限制 agent 对数据库与外部 HTTP API 的访问范围
- 对 MCP 工具调用做白名单、限流与数据外泄检测

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: **Secure, policy-enforced execution gateway for AI agents.**
> L9: agentsh sits *under* your agent/tooling—intercepting **file**, **network**, **process**, and **signal** activity (in
> L15: - **Drop-in shell/exec endpoint** that turns every command (and its subprocesses) into auditable events.

## 星数曲线

```mermaid
xychart-beta
    title "canyonroad/agentsh 星数(近 14 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-27", "2026-12-30"]
    y-axis "stars" 410 --> 425
    line [411, 412, 413, 414, 413, 414, 415, 416, 418, 419, 420, 423, 424, 424]
```

2026-12-01 411 → 2026-12-30 424（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `728030049f83` · [字段定义](../../DATASET.md)*
