# peg/rampart

⭐ 93 · Go · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/peg/rampart) · [官网](https://rampart.sh) · 个人维护

**为本地模型 AI 编码代理提供策略与审批控制的守门层**

Go 编写的策略与审批控制层，部署在 Claude Code、Codex、Cursor 等 AI 代理的 hooks、插件、代理进程等集成边界上，在宿主执行动作前对 shell、文件读取、网络、MCP 等调用做出 allow/ask/deny 判定。策略为 YAML 本地文件并热重载，`ask` 决策进入人工审批队列，审计记录哈希链化并脱敏凭证。核心策略引擎不依赖 LLM 或厂商流量；README 明确其是安全边界而非沙箱，看不到已放行进程内部的系统调用与流量。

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

- 执行前策略判定：对 shell/文件/网络/MCP 动作返回 allow、ask 或 deny
- 人工审批队列（dashboard/CLI）与哈希链审计追踪
- 本地无模型默认：策略引擎为 Go 二进制，核心执行与验证无需 LLM 调用
- 提供 MCP stdio 代理、shell wrap、LD preload 等非原生代理的接入方式

## 适用场景

- 为使用本地模型的编码代理统一设置操作白名单与危险命令拦截
- 要求敏感文件读取、kubectl 部署等动作先经人工审批
- 对多个 AI 代理工具保持一致的审计与决策留痕

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **Open-source policy and approval control for AI agents.**
> L17: Rampart adds operator-owned policies and a consistent audit trail across its
> L87: |**Local and model-free by default**|The policy engine is a Go binary. Core enforcement and verification do not req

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
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `4e67e1c8df42` · [字段定义](../../DATASET.md)*
