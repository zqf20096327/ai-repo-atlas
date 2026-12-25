# bharatsikka/hermeval

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/bharatsikka/hermeval) · [官网](https://bharatsikka.github.io/hermeval/) · 个人维护

**为开发者提供可复现的 LLM 评测：记录并核验分数依赖的全部输入**

hermeval 将构建系统的封闭性概念应用于 LLM 评测：评测用单个 TOML 文件声明，运行前对权重、数据集、渲染后的 prompt 做哈希核验，不匹配即拒绝运行；记录引擎版本、采样设置、硬件与软件环境。每个 run 按声明、已验证、封闭、复现四级标注并附修复建议。提供浏览器 UI 与 CLI，支持逐题逐 token 比较两次运行；`suite core` 基于 lm-evaluation-harness 0.4.13 的任务文件给出 GSM8K、ARC-Challenge、MMLU 结果。pip 路径最高到 verified，封闭级需 Nix flake。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行前哈希核验权重、数据集与渲染后的 prompt，不匹配即拒绝运行
- 四级清单：声明、已验证、封闭、复现，每项问题附修复行
- suite core 与 lm-evaluation-harness 0.4.13 逐题对齐（60,855 个 log-likelihood 完全一致）
- TOML 声明式 spec，浏览器 UI 可编写、运行并比较 run

## 适用场景

- 对比不同推理引擎跑同一 benchmark 的分数差异来源
- 核验隐藏引擎默认设置（如重复惩罚、起始 token）
- 在第二台机器上复现评测并获得逐字节一致的结果
- 评测前检查引擎启动方式与声明是否一致

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L17: hermeval runs a question set against an LLM inference engine and records
> L28: hermeval applies the build-system notion of hermeticity to LLM evaluation:
> L66: - **Pinned engines**: llama.cpp, Ollama, vLLM, SGLang, a transformers

## 星数曲线

```mermaid
xychart-beta
    title "bharatsikka/hermeval 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `bfa18d72c09c` · [字段定义](../../DATASET.md)*
