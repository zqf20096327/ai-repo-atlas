# can1357/oh-my-pi

⭐ 42,074 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/can1357/oh-my-pi) · [官网](https://omp.sh) · 组织维护 · 中文 README

**把 IDE 能力接入的终端编码 agent CLI**

由 Stencil Labs 维护、基于 Mario Zechner 的 Pi 分叉的编码 agent 命令行工具，以 TUI 形式运行。内置 31 个工具、14 个 LSP 操作与 28 个 DAP 调试操作，核心约 8 万行 Rust。机制包括：代码执行内核（Python 与 Bun worker）通过 loopback 桥回调 agent 工具、LSP 贯穿写操作、驱动 lldb/dlv/debugpy 调试器、流中规则注入、子代理 fan-out、评审模型 advisor、会话协作链接、基于内容哈希的 Hashline 编辑格式，以及将 ripgrep/glob/bash 等以进程内内建方式链接进二进制。支持 macOS、Linux、Windows 原生运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 100,404 位贡献者
- 涨星:近 1 天 **+138**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 1,574,014(100 个 release)
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 60+ 模型提供商目录、31 个内置工具、14 个 LSP 操作
- LSP 接入写操作与调试器驱动（lldb/dlv/debugpy）
- 子代理 fan-out 到隔离 worktree 并返回 schema 校验结果
- ripgrep/glob/bash 5.3 等 58 个工具进程内运行，无需 fork-exec

## 适用场景

- 在终端里让 agent 直接完成重命名、调试、代码评审等编码任务
- 多个子代理并行处理分支级或全库范围的代码评审
- 通过链接与队友共享或协作同一个 agent 会话

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3:  A coding agent with the IDE wired in.
> L21: **60+** providers · **31** built-in tools · **14** lsp ops · **28** dap ops · **~80k** lines of Rust core.
> L50: bun install -g @oh-my-pi/pi-coding-agent

## 星数曲线

```mermaid
xychart-beta
    title "can1357/oh-my-pi 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 39837 --> 42231
    line [40036, 40086, 40155, 40239, 40357, 40453, 40518, 40583, 40633, 40703, 40860, 40963, 41020, 41068, 41103, 41179, 41228, 41326, 41405, 41464, 41552, 41692, 41798, 41867, 41934, 41984, 42032]
```

2026-11-28 40,036 → 2026-12-27 42,032（+1,996）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `8113e98a66bb` · [字段定义](../../DATASET.md)*
