# tcsenpai/ringzero

⭐ 33 · Python · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/tcsenpai/ringzero) · [官网](https://tcsenpai.github.io/ringzero-site/) · 个人维护

**将语言模型与嵌入模型运行在 ring 0 内核的实验性操作系统**

一个在裸 x86-64 上启动、无 Linux 底层的实验性操作系统：语言模型（Qwen3.5）与嵌入模型（Qwen3-Embedding-0.6B）作为内核一部分在 ring 0 运行。语言模型在 shell 中对话并调用内核工具读写文件、运行程序；嵌入模型为系统提供语义记忆，索引笔记、文件与历史会话。内核由 Rust no_std 编写，推理引擎为汇编实现的 llm.asm；程序经 WASI 沙箱在内核内 Wasmtime 上运行。当前为实验状态，在 QEMU/KVM 中运行，真机支持尚在路线图。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 两个 Qwen 模型在 ring 0 内核内经共享推理引擎运行
- 嵌入模型建立语义记忆索引，跨重启持久化并可直接 /search 查询
- 内核约束的工具调用：按 schema 过滤 token，零格式错误调用
- Python/sqlite3/jq 等预编译程序在内核内 Wasmtime 上以 WASI 沙箱运行

## 适用场景

- 实验裸机内核内直接运行 LLM 的架构
- 在不依赖 Linux 的情况下用自然语言操作文件与程序
- 操作系统级的语义文件检索与持久化个人记忆

## 场景标签

`推理引擎` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5:  An operating system where the AI is part of the kernel.
> L14: ringzero boots on bare x86-64 (no Linux underneath) and runs two models in ring 0, next to the scheduler
> L17: - a **language model** (Qwen3.5) that you talk to at the shell: it answers, reads and writes your files and
> L19: - an **embedding model** (Qwen3-Embedding-0.6B) that gives the system a semantic memory: it indexes your

## 星数曲线

```mermaid
xychart-beta
    title "tcsenpai/ringzero 星数(近 17 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28"]
    y-axis "stars" 3 --> 35
    line [5, 11, 12, 14, 16, 17, 18, 19, 23, 24, 26, 27, 29, 31, 32, 33, 33]
```

2026-11-30 5 → 2026-12-28 33（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e22be4c97b09` · [字段定义](../../DATASET.md)*
