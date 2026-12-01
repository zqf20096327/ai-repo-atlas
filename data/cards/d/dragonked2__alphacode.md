# dragonked2/alphacode

⭐ 705 · Rust · MIT · 推送 2026-11-29 · [GitHub](https://github.com/dragonked2/alphacode) · [官网](https://alphacli.github.io/) · 个人维护

**终端里的免费开源 AI 编码代理，可改文件跑测试自动验证**

用 Rust 编写的终端 AI 编码代理：理解代码库、编辑文件、运行命令与测试、驱动真实 Firefox 会话、控制桌面应用，并自我验证后输出报告。工作流为理解-规划-执行-观察-验证循环，会话持久化到磁盘可恢复。内置免费模型，无需 API key 即可启动，也可接入多家模型服务。提供 Swarm 多代理并行模式、40+ 内置工具、技能/MCP 扩展机制，macOS/Linux 一行脚本安装，Windows 提供 PowerShell 安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置免费模型，无 API key 与注册即可启动
- 40+ 代理工具覆盖文件、shell、Web、Firefox 与桌面 UI
- Swarm 模式将大目标拆分给并行代理
- 会话持久化，可在重启、崩溃或 SSH 断开后恢复

## 适用场景

- 在终端里让代理修复 bug 并跑通测试
- 自动化测试网页表单并报告问题
- 通过 Swarm 多代理从多视角分析应用
- 让代理操控桌面应用完成计算等任务

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: **No API key needed to start.** Or bring Claude, GPT, Gemini, DeepSeek, GitHub Copilot, OpenRouter, Ollama, LM Studi
> L111: **AlphaCode is a free, open-source AI coding agent written in Rust that runs in your terminal.** Instead of only s
> L115: It is an open-source alternative to terminal coding agents such as Claude Code, Codex CLI, Aider, and OpenCode, wi

## 星数曲线

```mermaid
xychart-beta
    title "dragonked2/alphacode 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 418 --> 731
    line [491, 504, 513, 521, 526, 444, 571, 582, 587, 600, 610, 618, 623, 626, 628, 629, 631, 635, 640, 658, 674, 678, 682, 686, 691, 705, 705]
```

2026-10-29 491 → 2026-12-01 705（+214）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `aba50c545f72` · [字段定义](../../DATASET.md)*
