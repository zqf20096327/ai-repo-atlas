# neucine/affon

⭐ 46 · TypeScript · MPL-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/neucine/affon) · [官网](https://affon.ai) · 个人维护 · 中文 README

**TypeScript 科学计算与机器学习运行时，声明式张量程序与自动微分**

以 TypeScript 为宿主接口的计算运行时：用户以 Program 声明输入、参数与操作，可检查定义、由 derive 得到训练步，并在 Session 中于 CPU/Metal/CUDA 设备上执行。内置数据集管道、检查点持久化、优化器描述符（SGD/Adam/AdamW）、notebook 与示例。项目自述为实验性，验证目标以 CPU 与 Metal 为主，CUDA 测试覆盖较少；模块加载支持 ESM 子集而非通用 Node 兼容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 声明式 Program：类型化张量角色、显式状态、微分与编译为 Session 可执行体
- CPU、Metal、CUDA 设备放置，按内核能力下沉
- 数据集管道（表格/文本、tokenizer 适配器）与检查点持久化
- 第一方包覆盖模型、Hugging Face 集成、tokenizer 与 ONNX 执行

## 适用场景

- 在 TypeScript 生态中定义并训练张量程序与简单神经网络
- 让计算模型以可读的语义程序形式被检查与解释
- 在 macOS Metal 或 NVIDIA CUDA 设备上执行张量计算

## 场景标签

`模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: Affon is a Cyna-native runtime for TypeScript scientific computing and machine
> L109: - **Declarative compute Programs** with typed tensor roles, explicit state, differentiation, optimization, and com
> L117: - **First-party packages** for models, Hugging Face integration, tokenizers, and ONNX execution

## 星数曲线

```mermaid
xychart-beta
    title "neucine/affon 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-06"]
    y-axis "stars" 18 --> 48
    line [20, 21, 22, 24, 27, 37, 43, 46, 46]
```

2026-11-19 20 → 2026-12-06 46（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `20f4c50a33bb` · [字段定义](../../DATASET.md)*
