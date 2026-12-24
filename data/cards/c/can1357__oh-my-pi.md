# can1357/oh-my-pi

⭐ 41,867 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/can1357/oh-my-pi) · [官网](https://omp.sh) · 组织维护

**给开发者的编码 agent CLI：内置 60+ 提供商与 31 个工具**

由 Stencil Labs 维护的命令行编码 agent（Pi 的 fork），核心约 8 万行 Rust。内置 60+ 模型提供商接入、31 个工具、14 个 LSP 操作、28 个 DAP 调试操作。功能覆盖：Python/Bun 持久代码执行内核可回调 agent 工具、写入经 LSP（含 workspace/willRenameFiles 重命名）、lldb/dlv/debugpy 调试器驱动、流中正则规则注入、子代理 worktree 分发、advisor 审阅模型逐轮旁注、/collab 会话共享链接、内建 bash 5.3 引擎与 58 个 in-process 命令、/review 分级 P0-P3 评审、hashline 按内容锚点编辑、跨会话记忆（retain/learn/recall）。提供 curl 脚本、Homebrew、bun、Nix、Windows PowerShell、mise 安装途径，支持 macOS/Linux/Windows（bun ≥1.4.4）。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 100,404 位贡献者
- 涨星:近 1 天 **+138**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 1,574,014(100 个 release)
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 60+ 模型提供商接入，31 个内置工具，14 个 LSP 操作与 28 个 DAP 操作
- LSP 接入每次写入，重命名经 workspace/willRenameFiles 同步更新引用
- 子代理在隔离 worktree 中分发任务并返回 schema 校验结果
- 内建 bash 5.3 引擎与 58 个 in-process 命令行工具，同一二进制覆盖三平台

## 适用场景

- 在终端用 LLM agent 直接读写、搜索、调试代码库
- 把任务分发给多个子代理并行处理并汇总结论
- 与队友共享 agent 会话链接进行结对或围观

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  A coding agent with the IDE wired in.
> L21: **60+** providers · **31** built-in tools · **14** lsp ops · **28** dap ops · **~80k** lines of Rust core.
> L129: ## The Pi _you love_, with **batteries included**.

## 星数曲线

```mermaid
xychart-beta
    title "can1357/oh-my-pi 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 39537 --> 42078
    line [39748, 39886, 39967, 40036, 40086, 40155, 40239, 40357, 40453, 40518, 40583, 40633, 40703, 40860, 40963, 41020, 41068, 41103, 41179, 41228, 41326, 41405, 41464, 41552, 41692, 41798, 41867]
```

2026-11-25 39,748 → 2026-12-24 41,867（+2,119）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `07cec14fbee9` · [字段定义](../../DATASET.md)*
