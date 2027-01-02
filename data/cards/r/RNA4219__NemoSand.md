# RNA4219/NemoSand

⭐ 338 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/RNA4219/NemoSand) · 个人维护

**向冻结 LLM 零拷贝移植跨分词器条件记忆（Engram）的工具**

提供 Python 包与 CLI（nemosand / engram-graft），将预训练的条件记忆（Engram）查找表从供体模型移植到异构的冻结接收模型，不修改任何 GGUF 文件。关键机制包括因果 UTF-8 后缀桥接、基于共享词表锚点的线性投影对齐、post-sigmoid 流隔离与稀疏门控；附带 llama.cpp C++ 补丁、适配器训练脚本与实验验证数据。核心包零外部依赖（Python 3.10+ 标准库），训练适配器需安装可选 extras；运行 sidecar 需对 llama.cpp 打补丁并构建。模型检查点需从 Hugging Face 下载（供体 Engram 表 208.9 GB）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零拷贝移植：不修改 GGUF 文件，sidecar 仅占 153 MiB VRAM
- 跨分词器/跨架构：24 头因果 UTF-8 后缀桥接与 80,349 共享词表锚点对齐
- llama.cpp sidecar 运行时补丁，OpenAI 兼容服务器
- 附带 shuffled 对照与经验验证数据集（results/）

## 适用场景

- 在不微调冻结骨干模型的情况下移植条件记忆
- 在量化（IQ2_XS/MXFP4）骨干上弥补事实容量损失
- 在本地 llama.cpp 部署中接入外部 Engram 查找表

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L8: **Zero-copy cross-tokenizer, cross-architecture Conditional Memory (`Engram`) grafting onto frozen LLMs.**
> L20: - **`llama.cpp` Sidecar Runtime (`b13522`)**: Read-only `mmap` + batched `MADV_WILLNEED` NVMe readahead (Wave-1 `wa
> L23: > **Scope Note**: This repository provides the portable Python package/CLI (`nemosand` / `engram-graft`), adapter t

## 星数曲线

```mermaid
xychart-beta
    title "RNA4219/NemoSand 星数(近 11 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 73 --> 362
    line [97, 125, 207, 252, 267, 299, 309, 330, 337, 338, 338]
```

2026-12-21 97 → 2027-01-02 338（+241）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `6c16d6b0803a` · [字段定义](../../DATASET.md)*
