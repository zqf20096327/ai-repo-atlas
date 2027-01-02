# nagisanzenin/nagi-quant

⭐ 60 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/nagisanzenin/nagi-quant) · [官网](https://huggingface.co/nagisanzeninz/Muse-Glimmer-1.5-30B-Nagi-GGUF) · 组织维护

**面向 llama.cpp 的 2-bit GGUF 量化编译器与 Lean 4 证明集**

Nagi Quant 为原生 llama.cpp 提供低比特 GGUF 量化方案：编译器利用校准数据估计舍入敏感度，跨层分配比特并在导出前修正量化权重；提供 CDQ/Omega、VCQ、ACT 三种方法（ACT 针对稀疏专家模型），附 24 个 Lean 4 证明模块（318 项公理检查）与 36 条实证边界结论。README 发布六个量化构建的下载与困惑度数据，推理使用 llama.cpp 标准内核；验证需 Python（uv 运行 pytest）与 Lean 4.37.1，模型运行依赖 llama.cpp 与 Hugging Face CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种量化方法（CDQ/Omega、VCQ、ACT），最小构建 7.72 GiB、2.38 bpw
- 24 个 Lean 4 机器验证证明模块与 318 项公理检查
- 发布成对基准数据（WikiText-2、LiveCodeBench、IFEval、EvalPlus）
- MoE 模型提供含 embedding 分片的双文件下载方案

## 适用场景

- 为 llama.cpp 生成亚 10 GiB 的 2-bit 量化 GGUF 模型
- 复现或验证量化方法的 Lean 形式化证明
- 按困惑度与任务基准对比选择量化档位

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: Nagi pairs Lean 4 proofs with experiments on six low-bit GGUF builds for stock llama.cpp.
> L134: Nagi uses calibration data to estimate where rounding weights will change model outputs most. The compiler allocat

## 星数曲线

```mermaid
xychart-beta
    title "nagisanzenin/nagi-quant 星数(近 7 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 65
    line [5, 7, 8, 16, 45, 60, 60]
```

2026-12-26 5 → 2027-01-02 60（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `05a290ac9585` · [字段定义](../../DATASET.md)*
