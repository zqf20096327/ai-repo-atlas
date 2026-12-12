# opensec-git/Pi-Bolt

⭐ 948 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/opensec-git/Pi-Bolt) · [官网](https://pi-bolt.opensec.in) · 组织维护

**提前编译为原生可执行文件的 Pi 编码 agent**

将 Pi 编码 agent 以 ahead-of-time 方式编译为单个原生可执行文件，启动、流式输出、内存占用等指标相对 Node/Bun 版 Pi 有差异；命令、会话、设置、providers 与扩展与 Pi 兼容，运行无需 Node.js 或 Bun。提供 Linux/macOS/Windows/ARM64 与 Android (Termux) 构建，支持 curl/PowerShell、Homebrew、Scoop、npm、mise、AUR 多种安装方式，并可作为 ACP 编辑器 agent 面板或 MCP 服务器接入其他 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个原生可执行文件，无需 Node.js/Bun/JIT
- 兼容 Pi 的命令、会话、设置、providers 与扩展
- 可作为 ACP 编辑器 agent（Zed/JetBrains/VS Code/Neovim）或 MCP 服务器
- 提供 pi-bolt compile 将扩展编译进可执行文件

## 适用场景

- 在终端项目中启动编码 agent
- 接入 Zed/VS Code 等 ACP 编辑器的 agent 面板
- 作为 MCP 服务器被 Claude Code 等其他 agent 调用
- 在 Termux/树莓派等环境运行编码 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  The Pi coding agent, compiled ahead of time to native code.
> L36: Pi-Bolt is the Pi you already use, with the same commands, sessions, settings, providers and extensions, but every 
> L110: New to Pi? Run `/login` to connect a provider. Your Pi configuration in `~/.pi/agent` is used as is. Pi-Bolt insta

## 星数曲线

```mermaid
xychart-beta
    title "opensec-git/Pi-Bolt 星数(近 23 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 810 --> 933
    line [820, 827, 834, 841, 849, 851, 856, 860, 863, 869, 871, 874, 876, 880, 884, 886, 888, 889, 890, 897, 898, 901, 923]
```

2026-11-13 820 → 2026-12-12 923（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `d0dc0e4a95b0` · [字段定义](../../DATASET.md)*
