# opensec-git/Pi-Bolt

⭐ 966 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/opensec-git/Pi-Bolt) · [官网](https://pi-bolt.opensec.in) · 个人维护

**把 Pi 编码代理编译为原生单文件可执行，免 Node/Bun 运行**

Pi 编码代理的 AOT 编译发行版：将同一套命令、会话、设置、providers 与扩展预编译为机器码单可执行文件，覆盖 Linux x86-64/ARM64、macOS Apple silicon、Windows x64 与 Android Termux。README 给出与 Pi on Node/Bun 的启动时间、CPU、内存对比数据，提供 curl/PowerShell 安装脚本、Homebrew/Scoop/mise/npm/AUR 等多种安装途径，支持 `pi-bolt compile` 把运行时加载的扩展编译进二进制，并为重插件场景提供 JIT 变体。运行复用 `~/.pi/agent` 配置。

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

- 预编译为原生单文件可执行，无需 Node.js/Bun/npm
- 五种平台构建：Linux x64/ARM64、macOS、Windows x64、Android Termux
- `pi-bolt compile` 可将扩展编译进二进制，另提供 JIT 变体
- 可作为 ACP 编辑器代理面板或 MCP 服务器接入其他 agent

## 适用场景

- 在无 Node/Bun 环境的机器上运行 Pi 编码代理
- 在 Android Termux 或 ARM64 设备上使用编码代理
- 在 Zed/JetBrains/VS Code/Neovim 的 agent 面板中挂载编码代理
- 让其他 MCP agent 把编码任务委派给本工具

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  The Pi coding agent, compiled ahead of time to native code.
> L36: Pi-Bolt is the Pi you already use, with the same commands, sessions, settings, providers and extensions, but every 
> L200: - **Other agents:** `pi-bolt --mcp` is an MCP server; other agents give Pi-Bolt a task with
> L208: - **Compiled plugins:** `pi-bolt compile` compiles the extensions installed on this machine into your Pi-Bolt (Lin

## 星数曲线

```mermaid
xychart-beta
    title "opensec-git/Pi-Bolt 星数(近 25 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 822 --> 975
    line [834, 841, 849, 851, 856, 860, 863, 869, 871, 874, 876, 880, 884, 886, 888, 889, 890, 897, 898, 901, 923, 948, 954, 958, 963]
```

2026-11-17 834 → 2026-12-16 963（+129）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `2d490e4a1ca9` · [字段定义](../../DATASET.md)*
