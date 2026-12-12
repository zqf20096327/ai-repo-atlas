# neucine/affon

⭐ 47 · TypeScript · MPL-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/neucine/affon) · [官网](https://affon.ai) · 个人维护 · 中文 README

**TypeScript 科学计算与机器学习运行时**

以 TypeScript 为宿主接口的运行时：用户将计算定义为 Program（输入、参数与操作），可检查其定义、派生训练步骤，并在 Session 中于受支持设备上运行。内置声明式求导、SGD/Adam/AdamW 优化器、数据集管道、checkpoint 持久化、notebook 与可运行示例。通过 curl/PowerShell 安装脚本分发，也可用 Cyna 工具链从源码构建。README 声明项目处于实验阶段，CPU 与 Metal 为主要验证目标，CUDA 测试覆盖较少，不以 PyTorch API 完全兼容为目标。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 声明式 Program：类型化张量、显式状态、求导与优化
- CPU、Metal、CUDA 三种设备放置，带 kernel 能力感知的 lowering
- 数据集管道支持表格与文本工作流，含 tokenizer 适配器
- 一等包提供模型、Hugging Face 集成、tokenizer 与 ONNX 执行

## 适用场景

- 用 TypeScript 编写并训练可检查的计算模型
- 在 macOS（Metal）或 Linux（CUDA）上运行张量计算与训练
- 构建表格与文本数据管道并做 checkpoint 保存恢复

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L9: Affon is a Cyna-native runtime for TypeScript scientific computing and machine
> L12: You define a computation as a **Program**: its inputs, parameters, and operations.
> L109: - **Declarative compute Programs** with typed tensor roles, explicit state, differentiation, optimization, and com

## 星数曲线

```mermaid
xychart-beta
    title "neucine/affon 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-09", "2026-12-12"]
    y-axis "stars" 18 --> 49
    line [20, 21, 22, 24, 27, 37, 43, 46, 47, 47]
```

2026-11-19 20 → 2026-12-12 47（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `cc3167300303` · [字段定义](../../DATASET.md)*
