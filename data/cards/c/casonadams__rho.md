# casonadams/rho

⭐ 10 · Rust · 推送 2026-12-26 · [GitHub](https://github.com/casonadams/rho) · [官网](https://casonadams.github.io/rho/) · 个人维护

**本地隐私优先的 Rust 编码 agent CLI**

rho 是用 Rust 编写的终端编码 agent，以交互 REPL、headless 及 Agent Client Protocol（`--mode acp`）方式运行。内置 16 个工具覆盖文件读写编辑、LSP 诊断与重命名、shell 执行、fd/rg 搜索、子代理（各自 git worktree）、待办与记忆等；支持会话持久化与恢复（JSONL v3）、MCP 服务器接入、XML 定义的多代理工作流。隐私方面声明零遥测，shell 命令由 Guard Model（经 Ollama 的 qwen2.5-coder:7b）分类后放行或拦截。通过 cargo 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16 个内置工具：read/edit/lsp/bash/fd/rg/subagent/web_search 等
- 子代理各自 git worktree，只读调用并行执行
- Guard Model 用本地 Ollama 模型分类 shell 命令，fail-closed
- 声明零遥测，支持会话恢复与终端复用器逐 pane 绑定

## 适用场景

- 在终端里让 agent 读写代码、跑测试、提交修改
- 在 Zed 等 ACP 编辑器中接入 rho
- 对隐私敏感环境下的本地 AI 编码会话
- 用子代理/workflow 拆分多步编码任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: `rho` is a fast, clean, local, private, and secure coding agent CLI built in Rust.
> L180:  - Delegated **Guard Model** classification: automatically classifies shell commands using a fast local model (`qw
> L185:  - Full Model Context Protocol (MCP) support: `stdio` and `streamable-http` transports with static request headers

## 星数曲线

```mermaid
xychart-beta
    title "casonadams/rho 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `69d1b871d5e4` · [字段定义](../../DATASET.md)*
