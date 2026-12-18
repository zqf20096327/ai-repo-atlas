# yotsuda/SplashShell

⭐ 30 · C# · MIT · 推送 2026-12-15 · [GitHub](https://github.com/yotsuda/SplashShell) · [官网](https://www.npmjs.com/package/splashshell) · 个人维护

**让 AI 与用户共享同一终端会话的 MCP 服务器**

SplashShell 是一个 REPL 共享型 MCP 服务器：AI 通过它启动真实可见的终端窗口，运行 shell、语言 REPL 与调试器命令，且会话在多次工具调用间保持存活（模块加载、变量、断点状态不丢失）。用户可在同一窗口输入，密码类输入不经过 AI 可见的输出流。内置 19 个 YAML 适配器（4 shell、12 REPL、3 调试器），支持多 shell 管理、cwd 交接与控制台回收。以 NativeAOT 单文件分发，Windows 为主要目标平台，Linux/macOS 可用但有交互渲染缺口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话持久化：一次加载 PowerShell 模块或进入 pdb 后续命令复用同一进程
- 敏感输入直入终端，AI 不可见密钥（sudo、MFA、gpg 等）
- 19 个适配器统一驱动 shell/REPL/调试器，调试器有统一操作词汇
- OSC 633 命令生命周期标记解析，非提示符启发式；支持多控制台 cwd 漂移检测

## 适用场景

- 让 AI 在已加载 Az 模块的会话中连续执行云运维 cmdlet
- 涉及签名密钥/MFA 的构建发布流程中人工只在输入秘密时介入
- 让 AI 通过统一指令驱动 pdb/perldb/jdb 调试会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **A REPL-sharing MCP server for AI that actually holds a session.** Shell, Python, Node, a language debugger — whate
> L67: |`start_console`|Open a visible terminal window. Pick any adapter — shells (bash, pwsh, zsh, cmd), REPLs (python, n
> L123: splashshell runs as a stdio MCP server. When the AI calls `start_console`, splashshell spawns itself in `--console

## 星数曲线

```mermaid
xychart-beta
    title "yotsuda/SplashShell 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-12", "2026-12-16", "2026-12-18"]
    y-axis "stars" 26 --> 31
    line [27, 28, 29, 30, 30]
```

2026-12-04 27 → 2026-12-18 30（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `55cd75518a37` · [字段定义](../../DATASET.md)*
