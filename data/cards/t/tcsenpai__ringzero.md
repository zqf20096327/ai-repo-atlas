# tcsenpai/ringzero

⭐ 27 · Python · NOASSERTION · 推送 2026-12-12 · [GitHub](https://github.com/tcsenpai/ringzero) · [官网](https://tcsenpai.github.io/ringzero-site/) · 个人维护

**把语言模型与嵌入模型跑进 ring 0 内核的实验性操作系统**

一个直接启动于裸 x86-64（无 Linux 底层）的 Rust no_std 操作系统，在内核态运行两个模型：Qwen3.5 提供可通过 shell 对话、读写文件、运行程序的系统 agent，Qwen3-Embedding-0.6B 为系统提供语义记忆索引（笔记、文件、历史会话）。推理引擎为汇编编写的 llm.asm（Qwen3.5 扩展版），带工具调用语法约束、状态快照/undo、休眠恢复等机制。目前为实验性项目，仅在 QEMU/KVM 的 virtio 环境下运行，真机支持在路线图中。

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

- 语言模型与嵌入模型在 ring 0 内核态运行，共享同一推理引擎
- 嵌入模型为文件与会话建立语义索引，跨重启保留记忆
- 工具调用受语法约束，不确定的写操作先询问用户
- 支持对话状态快照、/undo /redo 分支与休眠恢复

## 适用场景

- 体验以 AI 为内核组成部分的操作系统实验
- 在 shell 中用自然语言管理文件与系统操作
- 用语义搜索查找个人笔记与会话内容

## 场景标签

`语义搜索` `推理引擎` · 领域:知识与检索

## 证据(README 行号)

> L5:  An operating system where the AI is part of the kernel.
> L14: ringzero boots on bare x86-64 (no Linux underneath) and runs two models in ring 0, next to the scheduler
> L17: - a **language model** (Qwen3.5) that you talk to at the shell: it answers, reads and writes your files and

## 星数曲线

```mermaid
xychart-beta
    title "tcsenpai/ringzero 星数(近 12 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 3 --> 29
    line [5, 11, 12, 14, 16, 17, 18, 19, 23, 24, 26, 27]
```

2026-11-30 5 → 2026-12-19 27（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `df532027bdf2` · [字段定义](../../DATASET.md)*
