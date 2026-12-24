# RNA4219/NemoSand

⭐ 207 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/RNA4219/NemoSand) · 个人维护

**为本地 LLM 推理提供跨模型条件记忆嫁接的 Python 工具库**

NemoSand 提供将预训练的 Engram 条件记忆查找表从捐赠模型嫁接到异构冻结接收模型的能力：通过因果 UTF-8 后缀桥接实现跨分词器哈希对齐，用共享词表锚点拟合线性投影，并在 llama.cpp 侧以只读 mmap sidecar 运行，不修改原 GGUF 文件。仓库提供 Python 包/CLI（nemosand / engram-graft）、适配器训练脚本、llama.cpp C++ 补丁与验证数据集 results/。核心包零外部依赖（Python 3.10+ 标准库），模型检查点需另行从 Hugging Face 下载。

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

- 零拷贝跨分词器因果 UTF-8 后缀桥接（CPU 侧 N-gram 查表）
- llama.cpp 只读 mmap sidecar 运行时，附 C++ 补丁与预训练适配器
- 核心包仅用 Python 3.10+ 标准库，零外部依赖
- 附 SHUFFLED_HASH 阴性对照与经验验证数据集

## 适用场景

- 为本地 GGUF 模型挂载另一个模型的条件记忆表
- 研究跨分词器、跨架构的模型能力嫁接
- 复现捆绑的量化差距闭合与事实检索评测

## 场景标签

`模型评测` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L8: **Zero-copy cross-tokenizer, cross-architecture Conditional Memory (`Engram`) grafting onto frozen LLMs.**
> L20: - **`llama.cpp` Sidecar Runtime (`b13522`)**: Read-only `mmap` + batched `MADV_WILLNEED` NVMe readahead (`11.0×` co
> L23: > **Scope Note**: This repository provides the portable Python package/CLI (`nemosand` / `engram-graft`), adapter t

## 星数曲线

```mermaid
xychart-beta
    title "RNA4219/NemoSand 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 86 --> 218
    line [97, 125, 207]
```

2026-12-21 97 → 2026-12-24 207（+110）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `b9eac5557faf` · [字段定义](../../DATASET.md)*
