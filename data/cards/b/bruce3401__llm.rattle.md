# bruce3401/llm.rattle

⭐ 3 · Shell · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/bruce3401/llm.rattle) · 个人维护

**形式化验证的小型 Llama 推理引擎，供研究者实验**

用 Rattle（Anthropic 的 Rust 类语言，编译器检查证明）编写的约 1,200 行 Llama 推理引擎，无 unsafe 代码。运行 llama2.c 的模型（float 或 INT8），可执行文件整体证明内存安全，INT8 点积的 AVX-512 机器码证明精确计算总和；transformer、tokenizer、sampler 等部分仅为测试未证明。声明为实验项目、非生产用途，非 Anthropic 官方项目。需 x86-64 Linux 与支持 AVX-512 VNNI 等指令的处理器；无 GGUF、mmap、batching 或 GPU 支持，仅在 stories15M/stories110M 上验证过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 可执行文件整体证明内存安全（对所有模型文件、提示与线程调度）
- INT8 点积的 AVX-512 机器码证明无溢出的精确整数和
- 提供 rustc 备用构建脚本（可跑 ARM），该路径无证明
- 基准测试对比 rustc 与 llama2.c 的 tokens/s 数据

## 适用场景

- 研究形式化验证在 LLM 推理引擎中的应用
- 本地运行 llama2.c 的小型故事模型生成文本
- 对比 INT8 与 f32 推理的性能数据

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A small Llama inference engine written in Rattle, Anthropic's Rust-like language whose compiler checks proofs. It is
> L10: $ bazel-bin/llm stories15M.bin -z tokenizer.bin -i "Once upon a time" -t 0 -n 60 -j 4 --q8
> L48: You need x86-64 Linux. `//:llm` needs a processor with AVX-512, including VNNI, VBMI, VBMI2 and VPOPCNTDQ, such as 

## 星数曲线

```mermaid
xychart-beta
    title "bruce3401/llm.rattle 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3d4b597d24b7` · [字段定义](../../DATASET.md)*
