# Shreyas652/DecompilAI

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/Shreyas652/DecompilAI) · 个人维护

**对 AI 反编译 C 代码做行为级差分测试的评测工具**

差分测试检查器：对同一函数的原始版本与反编译候选版本，在大量生成的确定性输入上并行运行并快照可观察状态（返回值、缓冲区、堆可达对象、stdout），报告首个行为分歧的输入。用 clang 读取函数签名生成 harness，可选 libFuzzer 语料增强。带 AddressSanitizer/UBSan 运行，输出五种裁决。原为强化学习训练反编译模型的 reward，也可作独立评测工具。仅支持 C 函数、x86-64 Linux、clang 18，默认不支持 struct 等签名类型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 生成边界偏置的确定性输入并逐一运行双版本比对
- libFuzzer 语料可选增强并缓存重放
- 五种裁决：no_divergence_found/diverges/no_compile/inconclusive/unsupported/error_original
- 捆绑 ghidra_prelude.h 以支持 Ghidra 伪 C 类型

## 适用场景

- 验证反编译重建的 C 函数在无测试用例时行为是否等价
- 作为强化学习训练反编译模型的 reward 信号
- 反编译器研究与 HumanEval-Decompile 类评测

## 场景标签

`模型评测` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L19: It was built as the reward for training a decompiler model with reinforcement
> L22: **Paper:** DecompilAI: Training LLM Decompilers on Behaviour, Not Tests
> L137: - the cheaper settings used as a training reward;

## 星数曲线

```mermaid
xychart-beta
    title "Shreyas652/DecompilAI 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-20 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `b02bb456f8c8` · [字段定义](../../DATASET.md)*
