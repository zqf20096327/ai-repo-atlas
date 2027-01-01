# fkkarakurt/Nerve

⭐ 59 · C · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/fkkarakurt/Nerve) · [官网](https://fkkarakurt.github.io/Nerve/) · 个人维护

**单头文件 C 机器学习库：训练网络、推理 LLM、符号回归**

Nerve 以多个互不依赖的单头文件 C 库提供机器学习能力：nerve.h 训练全连接网络，nerve_discover.h 做符号回归（数据输入、公式输出），nerve_infer.h 运行 Llama 风格 Transformer（int8/float），nerve_embed.h 提供 MiniLM 句子嵌入。仅需 C 编译器与 libm，无其他依赖；header-only 方式复制即用，另提供编译到 WebAssembly 的 npm 包供浏览器和 Node 使用。限制：无 GPU 支持，nerve_infer.h 仅读取 Llama 风格、SentencePiece 词表的模型。Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个互不依赖的单头文件，仅需 C 编译器与 libm
- 符号回归：在 100 个 Feynman 方程上 82/83 个达到 held-out R² ≥ 0.999
- Llama 风格模型 int8 推理，支持 draft decoding 与 OpenMP 多核
- 同一份 C 编译为 WebAssembly，提供 npm 包

## 适用场景

- 在无法部署 Python/Julia 运行时的嵌入式或 C 环境做推理与训练
- 从数值数据中发现公式（符号回归）
- 在浏览器或 Node 中运行方程发现与文本生成
- 教学与研究中的小型可复现实现

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L8: Machine learning in single C headers. Nerve trains networks, runs Llama-style
> L22: |`nerve_infer.h`|Llama-style Transformer inference, int8 or float|C99|`tests/test_infer.c`, `bench/infer`|

## 星数曲线

```mermaid
xychart-beta
    title "fkkarakurt/Nerve 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-20", "2026-12-27", "2027-01-01"]
    y-axis "stars" 56 --> 60
    line [57, 58, 59, 59]
```

2026-12-03 57 → 2027-01-01 59（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `56c3044d8408` · [字段定义](../../DATASET.md)*
