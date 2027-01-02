# yotsuda/SplashShell

⭐ 31 · C# · MIT · 推送 2026-12-25 · [GitHub](https://github.com/yotsuda/SplashShell) · [官网](https://www.npmjs.com/package/splashshell) · 个人维护

**共享终端 MCP 服务器：让 AI 与用户在同一 shell 会话协作**

面向 AI 编码客户端的 MCP 服务器，以自包含 NativeAOT 二进制分发（Windows x64/Linux x64/macOS arm64，无运行时前置）。核心机制：为 AI 打开真实可见的终端窗口并保持会话持久——支持 pwsh/bash/zsh/cmd、13 种语言 REPL 和 3 种调试器共 20 个 YAML 声明式适配器；AI 可发送命令、读取屏幕快照、发送按键，用户可随时在同一窗口输入。秘密输入（sudo、MFA）只进终端不进 AI 可见输出流。多 shell 场景含 cwd 自动交接与漂移检测。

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

- 20 个适配器：4 种 shell、13 种 REPL、3 种调试器，统一命令词汇驱动调试器
- 会话持久化：Import-Module Az 冷导入一次后后续 cmdlet 毫秒级执行
- 秘密输入直接进入终端而非 AI 可见输出流（sudo/SSH MFA/gpg 场景）
- 并发场景自动路由：busy 时在源 cwd 启动同族兄弟 console，手动 cd 触发漂移告警

## 适用场景

- 让 AI 助手在 Azure/AWS 等 PowerShell 模块生态中执行连续运维操作
- 代码签名、sudo、双因素认证等需人工输入秘密的构建发布流水线
- AI 逐步驱动 pdb/jdb/perldb 调试会话而无需重启进程
- 多人机共用一个终端窗口实时查看 AI 执行的每条命令

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: # SplashShell — REPL-sharing MCP for AI Co-Driving
> L9: No runtime prerequisite — splashshell ships as a self-contained NativeAOT binary (~15–17 MB) for Windows x64, Linux 
> L63: splashshell gives AI a **stateful and visible** REPL session — the same window you can read along with and type int

## 星数曲线

```mermaid
xychart-beta
    title "yotsuda/SplashShell 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-12", "2026-12-16", "2027-01-01", "2027-01-02"]
    y-axis "stars" 26 --> 32
    line [27, 28, 29, 30, 31, 31]
```

2026-12-04 27 → 2027-01-02 31（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5372636f5e93` · [字段定义](../../DATASET.md)*
