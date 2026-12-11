# can1357/oh-my-pi

⭐ 40,860 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/can1357/oh-my-pi) · [官网](https://omp.sh) · 组织维护 · 中文 README

**给开发者的 CLI 编码 agent：把 IDE 能力接入 agent**

由 Stencil Labs 维护、基于 Pi 分叉的终端编码 agent（omp），以 npm/bun 包与预编译二进制分发，支持 macOS/Linux/Windows。内置 31 个工具、14 个 LSP 操作与 28 个 DAP 调试操作，宣称支持 60+ 模型 provider。核心机制包括：Python/Bun 持久内核与工具回环调用、重命名走 workspace/willRenameFiles 的 LSP 写入、lldb/dlv/debugpy 调试器驱动、流中规则注入、subagent 分工、advisor 第二模型审阅、基于内容 hash 的编辑格式、会话共享与跨会话记忆。贡献目前采取试用性开放 PR 政策。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 100,404 位贡献者
- 涨星:近 1 天 **+138**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 1,574,014(100 个 release)
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- LSP 与 DAP 接入：重命名、诊断与 lldb/dlv/debugpy 调试由 agent 直接驱动
- 多模型支持（宣称 60+ provider）与 advisor 第二模型逐轮审阅
- subagent 分工与 schema 校验结果回传，Agent Hub 实时查看
- 基于内容 hash 的编辑锚点与流中规则注入机制

## 适用场景

- 在终端里让 agent 执行带 LSP 诊断的重构与重命名
- 让 agent 附加 lldb/dlv 调试原生或 Go 程序
- 用 subagent 并行处理多个代码修改任务
- 通过链接让队友实时加入或旁观 agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  A coding agent with the IDE wired in.
> L21: **60+** providers · **31** built-in tools · **14** lsp ops · **28** dap ops · **~80k** lines of Rust core.
> L17:  Built by Stencil Labs · Fork of Pi by @mariozechner

## 星数曲线

```mermaid
xychart-beta
    title "can1357/oh-my-pi 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 38625 --> 41063
    line [38828, 38954, 39024, 39109, 39208, 39308, 39406, 39481, 39536, 39591, 39660, 39748, 39886, 39967, 40036, 40086, 40155, 40239, 40357, 40453, 40518, 40583, 40633, 40703, 40860, 40860]
```

2026-11-12 38,828 → 2026-12-11 40,860（+2,032）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `1176c1630d14` · [字段定义](../../DATASET.md)*
