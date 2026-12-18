# neucine/affon

⭐ 47 · TypeScript · MPL-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/neucine/affon) · [官网](https://affon.ai) · 个人维护 · 中文 README

**TypeScript 科学计算与机器学习运行时：定义程序并在设备上训练运行**

以 Program/Session 为核心抽象的 TypeScript 运行时：声明式定义输入、参数与运算，可检查计算结构、由变换派生训练步骤并在 CPU/Metal/CUDA 设备上执行。内置 autograd 微分、SGD/Adam/AdamW 优化器、数据管道与 checkpoint 持久化，附模型包、Hugging Face 集成、ONNX 执行与解码器 LM 参考应用。项目自称 experimental，聚焦有文档的科学计算/ML 子集而非通用 Node 兼容，Metal 加速为部分覆盖。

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

- 声明式 Program：类型化张量角色、显式状态、微分与编译 lowering
- CPU/Metal/CUDA 设备放置，kernel 能力感知
- SGD/Adam/AdamW 不可变优化器描述符与 optimize(model, loss, optimizer) 组合
- 表格/文本数据集管道、tokenizer 适配器与 checkpoint 持久化

## 适用场景

- 用 TypeScript 编写并训练张量/神经网络程序
- 在 macOS Metal 或 NVIDIA CUDA 上做 GPU 加速计算
- 复现官方 decoder 语言模型参考工作负载

## 场景标签

`模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: Cyna-hosted TypeScript runtime for scientific computing and machine learning
> L9: Affon is a Cyna-native runtime for TypeScript scientific computing and machine
> L109: - **Declarative compute Programs** with typed tensor roles, explicit state, differentiation, optimization, and com

## 星数曲线

```mermaid
xychart-beta
    title "neucine/affon 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-09", "2026-12-18"]
    y-axis "stars" 18 --> 49
    line [20, 21, 22, 24, 27, 37, 43, 46, 47, 47]
```

2026-11-19 20 → 2026-12-18 47（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `b690986912f8` · [字段定义](../../DATASET.md)*
