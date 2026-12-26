# baguvics/qwen4-langleak-fix

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/baguvics/qwen4-langleak-fix) · [官网](https://huggingface.co/Baguvics/Qwen4-35B-A3B-langleak-fix-LoRA) · 个人维护

**修复 Qwen4-35B-A3B 语言混杂问题的 LoRA 适配器与合并工具**

针对 Qwen4-35B-A3B 在非中英回答中混入中文字符或英文单词的问题，提供 llama.cpp 可加载的 LoRA 适配器（44 MB F16 GGUF）、可选的输出矩阵 head 文件（12 种语言）以及无 LoRA 支持的运行时可用的合并版 GGUF 和 merge_gguf.py 合并脚本。泄漏计数以作者自维护的 langleak-bench 基准测量（DOI 已给出）。项目声明已于 2026-12-11 结束，不再出新适配器，文件保持可用。限制：仅测过 llama.cpp 单一量化，生成速度慢数个百分点，泄漏减少而非清零，日语/中文不在 head 设计范围内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- LoRA 适配器可在未打补丁的 llama.cpp 运行时加载，与 LPFchan 的 LoRA 可叠加
- 可选 head 文件按语言降低混淆 token 的输出权重，覆盖 12 种语言
- 提供 tools/merge_gguf.py 将适配器烘焙进任意 GGUF 权重，供 LM Studio/Ollama/Strata 使用
- 所有泄漏计数由 langleak-bench 基准测量，提示与答案公开

## 适用场景

- 在 llama.cpp 本地运行 Qwen4-35B-A3B 时减少德语/俄语等回答中的中英文混入
- 为不支持运行时 LoRA 的本地前端生成合并版模型文件
- 为其他用户复现该模型的语言泄漏测量与 head 构建流程

## 场景标签

`微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: # qwen4-langleak-fix: fixes for the language leaks of Qwen4-35B-A3B in llama.cpp
> L3: Qwen4-35B-A3B sometimes puts Chinese characters or English words into an answer written in another language
> L29: 1. Download `Qwen4-35B-A3B-langleak-fix-LoRA-v1.0-F16.gguf` (44 MB), the adapter made here:

## 星数曲线

```mermaid
xychart-beta
    title "baguvics/qwen4-langleak-fix 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `943df95c86c3` · [字段定义](../../DATASET.md)*
