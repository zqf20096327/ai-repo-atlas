# opensec-git/Pi-Bolt

⭐ 880 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/opensec-git/Pi-Bolt) · [官网](https://pi-bolt.opensec.in) · 组织维护

**将 Pi 编码 agent 预编译为单一原生可执行文件，供开发者快速启动**

Pi-Bolt 把 Pi 编码 agent 在构建时编译为机器码，发布为覆盖 Linux x86-64/ARM64、macOS（Apple silicon）、Windows x64 与 Android（Termux）的单一可执行文件，运行无需 Node.js、Bun 或 npm。与 Node/Bun 上的 Pi 使用相同命令、会话、设置、providers 与扩展，配置复用 ~/.pi/agent；通过 pi-bolt compile 可把常用扩展编译进可执行文件，重负载扩展可切换 JIT 构建变体。支持 curl/PowerShell 脚本、Homebrew、Scoop、mise、npm、AUR 等安装途径，并可通过 --acp 接入 Zed/JetBrains/VS Code/Neovim 编辑器、通过 --mcp 作为 MCP server 供其他 agent 调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一原生可执行文件，无需 Node.js/Bun/npm 运行环境
- 与 Pi 共用命令、会话、设置、providers 与扩展，配置在 ~/.pi/agent
- --acp 接入 Zed、JetBrains、VS Code、Neovim 等编辑器 agent 面板；--mcp 作为 MCP server
- pi-bolt compile 将扩展编译进可执行文件；提供 JIT 变体支持 bun:ffi 重负载插件

## 适用场景

- 在无 Node 环境的机器上直接运行 Pi 编码 agent
- 在 Termux 的 Android 设备上使用编码 agent
- 在 Zed/JetBrains/VS Code 等编辑器中运行 agent 面板
- 让 Claude Code 等其他 agent 通过 MCP 调用 Pi-Bolt 执行任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  The Pi coding agent, compiled ahead of time to native code.
> L194: - **Editors:** `pi-bolt --acp` runs Pi-Bolt in the agent panel of Zed, JetBrains IDEs, VS Code, Neovim and other

## 星数曲线

```mermaid
xychart-beta
    title "opensec-git/Pi-Bolt 星数(近 25 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 498 --> 914
    line [642, 654, 668, 678, 684, 532, 764, 789, 803, 814, 820, 827, 834, 841, 849, 851, 856, 860, 863, 869, 871, 874, 876, 880, 880]
```

2026-10-29 642 → 2026-12-01 880（+238）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `85feaf3b9baf` · [字段定义](../../DATASET.md)*
