# opensec-git/Pi-Bolt

⭐ 1,365 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/opensec-git/Pi-Bolt) · [官网](https://pi-bolt.opensec.in) · 组织维护

**给 Pi 编码代理用户的原生 AOT 编译版可执行文件**

将 Pi 编码代理预先编译为单个原生可执行文件的发行版：通过 Bun 打包为字节码，再由 AOT 编译器将函数编译为 x86-64/ARM64 机器码，并内嵌预构建堆。现有 Pi 的命令、会话、设置、providers 与登录配置直接沿用，扩展无需改动即可运行。提供 curl/powershell 脚本、Homebrew、npm、Scoop 等多平台安装途径，覆盖 macOS、Linux、Windows、ARM64 与 Android（Termux）。README 中的启动速度、CPU 与内存数据为该项目自行给出的对比结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 整体 AOT 编译为单个原生可执行文件，启动时无需解析或 JIT 编译
- 支持子代理并行、扩展编译进二进制、进程内 grep/find（无需安装 ripgrep/fd）
- 通过 ACP 接入 Zed/JetBrains/VS Code/Neovim，通过 MCP 服务于 Claude Code、Codex、Cursor
- Android 应用可经 LAN/Tailscale/Cloudflare 隧道远程控制会话

## 适用场景

- 在低配置或移动设备上运行编码代理
- 在 Zed、VS Code 等 IDE 中以 ACP 方式使用 Pi
- 通过 MCP 让 Claude Code、Codex、Cursor 调用 Pi-Bolt

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  The Pi coding agent, compiled ahead of time to native code.
> L62: - **The same Pi.** Commands, sessions, settings, providers and logins carry over; every Pi extension runs unchanged
> L66: - **Editors and other agents.** `pi-bolt --acp` runs in Zed, JetBrains IDEs, VS Code and Neovim; `pi-bolt --mcp` se

## 星数曲线

```mermaid
xychart-beta
    title "opensec-git/Pi-Bolt 星数(近 25 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 836 --> 1413
    line [884, 886, 888, 889, 890, 897, 898, 901, 923, 948, 954, 958, 963, 966, 973, 974, 1050, 1133, 1178, 1199, 1229, 1300, 1321, 1357, 1365]
```

2026-12-02 884 → 2026-12-31 1,365（+481）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c8a9068c4495` · [字段定义](../../DATASET.md)*
