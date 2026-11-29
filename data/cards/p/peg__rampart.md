# peg/rampart

⭐ 93 · Go · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/peg/rampart) · [官网](https://rampart.sh) · 组织维护

**AI agent 的本地策略防火墙：审计并控制 agent 行为**

以 Go 编写的策略引擎，部署在 agent 工具的钩子、插件、代理与进程边界处，对 shell、文件、网络、MCP 等动作在执行前做本地策略判定（deny/ask/放行），生成哈希链审计日志，并支持人工审批队列。面向运维/开发者，为 OpenClaw、Claude Code、Codex、Cursor 等 agent 提供统一管控。策略为本地 YAML 热重载，默认无需 LLM 调用；自身是策略边界而非沙箱，无法观测已放行进程内部的任意系统调用与流量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 执行前策略判定：deny/ask/放行，选择性人工审批
- 哈希链审计日志，凭证形状脱敏
- 本地 YAML 策略热重载，核心执行不依赖 LLM
- 多集成边界：原生钩子/插件、MCP stdio 代理、shell wrap/preload

## 适用场景

- 限制 AI coding agent 读取 SSH 私钥等敏感文件
- 对 kubectl apply 等高危命令强制人工审批
- 为团队提供 agent 操作的统一审计追踪
- 通过 MCP 代理管控无原生钩子的 agent

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **Open-source policy and approval control for AI agents.**
> L20: It sits at supported hooks, plugins, proxies, and process boundaries; evaluates
> L86: |**Local and model-free by default**|The policy engine is a Go binary. Core enforcement and verification do not req

## 星数曲线

```mermaid
xychart-beta
    title "peg/rampart 星数(近 4 点)"
    x-axis ["2026-10-27", "2026-11-08", "2026-11-22", "2026-11-29"]
    y-axis "stars" 90 --> 94
    line [91, 92, 93, 93]
```

2026-10-27 91 → 2026-11-29 93（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `56ec14959996` · [字段定义](../../DATASET.md)*
