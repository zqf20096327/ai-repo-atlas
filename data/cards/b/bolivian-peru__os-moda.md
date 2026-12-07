# bolivian-peru/os-moda

⭐ 123 · Rust · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/bolivian-peru/os-moda) · [官网](https://os.moda) · 个人维护

**面向 AI agent 的 NixOS 服务器：对话式运维替代 SSH**

将一台服务器转换为 AI agent 可操作的 NixOS 主机：10 个 Rust 守护进程提供 92 个结构化 MCP 工具，agent 通过类型化调用管理健康检查、配置、部署与崩溃恢复；每次系统变更为原子事务，可一条命令回滚，并以 SHA-256 哈希链审计账本记录。运行时可插拔，在 Claude Code（默认）与 OpenClaw 间切换，无需重建。README 自述为个人研究级项目，shell/file 工具尚未接入审批门，要求在一次性服务器上运行而非生产环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 10 个 Rust 守护进程 + 92 个结构化 MCP 工具的类型化系统访问
- NixOS 原子回滚：每次系统变更可一条命令撤销
- SHA-256 哈希链 append-only 审计账本与组件分级 STATUS.md
- 模块化网关支持在 Claude Code / OpenClaw 运行时间零停机切换

## 适用场景

- 一个人运维自己的服务器时用自然语言替代 SSH
- 为 AI agent 提供带凭证管理与崩溃恢复的运行主机
- 小团队让 agent 处理例行运维并保留审计痕迹
- 在一次性服务器上实验 AI agent 自动化运维

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: ### An operating system built for AI agents.
> L37: osModa is the other half: **the machine itself is AI-native.** 92 structured tools across 10 Rust daemons give the 
> L58: 1. **Install** — `curl | bash` the installer (or add the flake to NixOS). The installer converts to NixOS, builds t

## 星数曲线

```mermaid
xychart-beta
    title "bolivian-peru/os-moda 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-22", "2026-11-26", "2026-12-07"]
    y-axis "stars" 119 --> 124
    line [120, 121, 122, 123, 122, 123, 123]
```

2026-11-07 120 → 2026-12-07 123（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `ebd0c06dd461` · [字段定义](../../DATASET.md)*
