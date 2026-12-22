# codelion/adaptive-classifier

⭐ 578 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/codelion/adaptive-classifier) · 个人维护

**面向开发者的动态文本持续学习分类库**

开源 Python 库，用于随样本或标签变化的文本分类：从任意 HuggingFace transformer 出发，可在运行时新增示例或新类别而无需从头重训。预测混合原型相似度（FAISS）与可训练神经分类头（EWC 保护），支持校准置信度、分布外检测与弃答；内置 ONNX Runtime 提供 2-4 倍 CPU 推理加速，并提供战略分类防御、scikit-learn 接口与 HTTP 服务。通过 PyPI 安装，模型可保存/加载并导出 ONNX。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行时新增类别与示例，无需从零重训
- FAISS 原型记忆 + EWC 保护的神经头混合预测
- 内置 ONNX Runtime，CPU 推理零代码改动加速
- scikit-learn 兼容接口与 ONNX 跨运行时部署（C#/Node/浏览器）

## 适用场景

- 随业务变化不断新增类别的工单/客服文本分类
- 按主题标签动态扩展的查询分类与文本打标
- 生产环境 CPU 部署下需要快速推理的分类服务
- 可能被对抗性操纵的分类场景启用战略防御模式

## 场景标签

 · 领域:机器学习/文本分类

## 证据(README 行号)

> L12: Adaptive Classifier is an open-source Python library for text classification when your examples or labels change ov
> L32: - **✅ Knows What It Doesn't Know** - Calibrated confidence, prediction sets, out-of-distribution detection and abst
> L95: pip install adaptive-classifier

## 星数曲线

```mermaid
xychart-beta
    title "codelion/adaptive-classifier 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 575 --> 579
    line [577, 576, 577, 576, 577, 578, 578]
```

2026-11-23 577 → 2026-12-22 578（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `d27512a9eabf` · [字段定义](../../DATASET.md)*
