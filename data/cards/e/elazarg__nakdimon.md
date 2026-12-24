# elazarg/nakdimon

⭐ 51 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/elazarg/nakdimon) · [官网](https://nakdimon.org) · 个人维护

**希伯来语尼库德标注模型：为无点文本添加元音符号**

Nakdimon 为希伯来语输入添加 niqqud 元音点并保留完整拼写，基于 ONNX Runtime 本地离线运行，无需词典、外部服务或 TensorFlow。Python 与 JavaScript 共享同一文本规范与模型，另提供浏览器静态 demo。v2 为 532 万参数循环模型（21.3 MB），PyTorch 训练；v1 复现需使用 0.2.1 版本或 naacl-2022 快照，原始训练实现与现代化包不保证完全一致。Qamats qatan 折叠问题尚未解决。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 ONNX Runtime 离线推理，安装后无需联网与外部服务
- Python 3.12+ 与 Node/浏览器（onnxruntime-web）双运行时，共享同一模型与文本规范
- v2 双向 LSTM 模型附正确修正语料库训练与词准确率评估（90.32%）
- wheel 内置模型与模型卡，支持自定义 ONNX 模型

## 适用场景

- 为希伯来语无点文本批量添加元音标注（diacritize input.txt -o output.txt）
- 在浏览器或 Node 应用中嵌入希伯来语标注功能
- 复现论文实验或基于修正语料库训练新模型

## 场景标签

 · 领域:NLP/文本处理

## 证据(README 行号)

> L3: Nakdimon adds Hebrew niqqud while preserving the input's full spelling. It runs
> L7: **Version 2.0** ships a 5.32-million-parameter recurrent model (21.3 MB), trained
> L34: python -m pip install "nakdimon==2.0.0"

## 星数曲线

```mermaid
xychart-beta
    title "elazarg/nakdimon 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 50 --> 52
    line [51, 51]
```

2026-11-25 51 → 2026-12-24 51（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9bd0f096014d` · [字段定义](../../DATASET.md)*
