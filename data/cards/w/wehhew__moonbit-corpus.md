# wehhew/moonbit-corpus

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/wehhew/moonbit-corpus) · [官网](https://wehhew.github.io/moonbit-corpus-site/) · 个人维护 · 中文 README

**编译器与 Wasm 沙箱校验的 MoonBit 1.0 LLM 训练语料与评测集**

面向 MoonBit 1.0 语言的 LLM 训练资源：从官方与社区宽松许可仓库采集 4,106 个 mooncakes 模块，构建 CPT/SFT/RLVR 四个 Parquet 配置，经 moonc 编译器校验、Wasm 沙箱执行与 5 层 QA 门禁去污染。附带 3 个模型家族（Qwen/Seed-Coder/Gemma）共 736 个锁定任务的评测框架，使用 verl/TRL GRPOTrainer 做 RLVR 训练，并提供开源权重检查点（GGUF 与 LoRA）。数据集文档 docs/ 目录以中文编写。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CPT/SFT/RLVR 四配置 Parquet 数据集，含 9 列溯源元数据（sha256、license、cluster 等）
- moonc 编译器校验 + 零权限 Wasm 沙箱奖励服务器（verl/TRL GRPOTrainer）
- 3 家族 736 任务锁定评测集（HumanEval/MBPP/McEval-Hard 的 MoonBit 版）
- 开源 GGUF 与 LoRA 检查点，可经 Ollama 一条命令本地运行

## 适用场景

- 为 MoonBit 语言微调代码生成模型获取 CPT/SFT/RLVR 数据
- 在锁定的 736 任务基准上评测自己的模型并提交排行榜
- 复现编译器校验语料与 Wasm 沙箱的完整流水线

## 场景标签

`代码生成` `模型评测` `微调` `强化学习` · 领域:编码与开发

## 证据(README 行号)

> L5: > Compiler- and Wasm-sandbox-verified **MoonBit 1.0** LLM training corpus (**CPT**, **SFT**, and verifiable **RLVR**
> L19: `moonbit-corpus` constructs a reproducible, contamination-free, toolchain-verified training suite so large language
> L89: |**`rl_verifiable`**|`train`, `validation`|**252 train + 23 val**|Strictly permissive (`64` `rl_exclusive` clusters

## 星数曲线

```mermaid
xychart-beta
    title "wehhew/moonbit-corpus 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-30", "2027-01-01"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-09 4 → 2027-01-01 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `4d7575067724` · [字段定义](../../DATASET.md)*
