# RYOITABASHI/Shelly

⭐ 80 · TypeScript · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/RYOITABASHI/Shelly) · [官网](https://ryoitabashi.github.io/) · 个人维护

**让 AI agent 安全使用 Android 手机的本地运行时**

运行在 Android 手机上的终端与 agent 运行时：内置 bash、Git、Node.js、Python、SQLite 等真实二进制工具，agent 的命令经过其权限门控（分类拒绝/现场询问/外部来源降权），并在本机记录审计日志。通过 llama.cpp 在手机上运行本地模型实现离线聊天与写作任务，也可接入 Codex/Claude Code 等云端 agent。对外提供 MCP 服务器（默认关闭），任意 MCP 客户端可按工具组与令牌连接。限制：仅在一台 Galaxy Z Fold6 上验证，编程类任务需联网。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 手机本机运行 Shell/Git/Node.js/Python，无需 PC、中继服务器与 root
- llama.cpp 本地模型离线运行聊天与写作任务，含锁屏与定时执行
- 权限门控：危险命令拒绝、越界操作现场询问、审计日志留痕
- MCP 服务器按工具组开放，令牌认证，默认关闭

## 适用场景

- 让 AI agent 在手机上自主执行定时写作/聊天任务
- 通过 MCP 从电脑远程操作手机上的终端与文件
- 在飞行模式下用本地模型完成写作与记录

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L14: Shelly is a real terminal and agent runtime that lives on the phone. It is not an assistant. It is the layer your a
> L21: - **Any MCP agent can connect.** The server is off by default.
> L47: **1. Add a model that runs on the phone.** Open **Settings → Local LLM**, run the llama.cpp setup, and download a m

## 星数曲线

```mermaid
xychart-beta
    title "RYOITABASHI/Shelly 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 75 --> 81
    line [76, 77, 78, 79, 80, 80]
```

2026-11-27 76 → 2026-12-26 80（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6d7e24338a3b` · [字段定义](../../DATASET.md)*
