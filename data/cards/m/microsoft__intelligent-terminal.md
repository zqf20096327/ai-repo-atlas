# microsoft/intelligent-terminal

⭐ 2,396 · C++ · MIT · 推送 2026-12-24 · [GitHub](https://github.com/microsoft/intelligent-terminal) · [官网](https://devblogs.microsoft.com/commandline/announcing-intelligent-terminal-version-0-1/) · 组织维护

**Windows Terminal 分叉版：在命令行中原生集成 AI agent**

Windows Terminal 的实验性分叉版，与原版并行安装，保留标签页、配置文件、主题、快捷键等功能。通过 Agent Client Protocol (ACP) 接入任意兼容的 agent CLI（默认 GitHub Copilot CLI，未检测到时经 WinGet 自动安装），提供停靠式 agent 面板（带 shell 输出上下文、命令建议的运行/复制确认）、显示 OSC 7501 实时状态的侧栏、错误检测与修复、BYOK 自定义端点/本地模型、会话管理与 token 用量显示。要求 Windows 10 2004 (19041) 或更高版本及一个受支持的 agent CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 ACP 接入任意兼容 agent CLI，自动检测 Copilot/Claude/Codex/Gemini/OpenCode/Antigravity
- agent 面板跨 shell（PowerShell、Bash/WSL）具备 shell 输出上下文，命令建议需用户确认运行
- 侧栏与状态栏实时显示 agent 会话进度、剩余上下文与费用（OSC 7501）
- BYOM/BYOK：连接本地模型或自选托管端点

## 适用场景

- 在终端内直接向 agent 询问 shell 报错并选择是否应用修复
- 在侧栏同时监控多个 agent 与自身工具的运行进度
- 通过本地模型处理终端内容而不复制到其他应用

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L18: Intelligent Terminal is an experimental fork of Windows Terminal with native agent integration. It installs alongsi
> L20: Intelligent Terminal works with any Agent Client Protocol (ACP)-compatible agent CLI. Install your preferred agent 
> L23: Intelligent Terminal takes all the features you love in Windows Terminal such as: tabs, profiles, themes, settings,

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/intelligent-terminal 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2266 --> 2407
    line [2277, 2282, 2284, 2285, 2286, 2290, 2295, 2297, 2307, 2314, 2318, 2326, 2352, 2354, 2358, 2365, 2366, 2371, 2374, 2376, 2380, 2385, 2384, 2386, 2393, 2395, 2396]
```

2026-11-26 2,277 → 2026-12-25 2,396（+119）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `178309b56e53` · [字段定义](../../DATASET.md)*
