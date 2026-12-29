# ardoco/magika

⭐ 16 · Java · Apache-2.0 · 推送 2026-11-12 · [GitHub](https://github.com/ardoco/magika)

**Google magika 文件类型检测的 Java 库封装**

将 Google 的 magika 深度学习文件类型检测工具移植为 Java 库，发布于 Maven Central，供 Java 项目作为依赖调用。内置 ONNX 格式的 magika standard_v3_3 模型，通过 FileTypePredictor API 对文件路径或字节数组输出文件类型预测。支持三种置信模式（HIGH_CONFIDENCE/MEDIUM_CONFIDENCE/BEST_GUESS）控制标签上报阈值；Prediction 记录包含 label、probability、dlLabel 及覆盖原因。不做 polyglot 检测，也不提供 CLI（指向原版项目）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 ONNX 版 magika standard_v3_3 分类模型（数 MB 级，CPU 毫秒级推理）
- 提供 predictFileType/predictBytes 简单 API
- 三种 PredictionMode 控制置信阈值语义
- Prediction 记录含 label、probability、dlLabel 与覆盖原因

## 适用场景

- 在 Java 服务端识别上传文件的 MIME/文件类型
- 对二进制与文本文件做内容级类型检测
- 按置信阈值决定是否采信模型标签

## 场景标签

 · 领域:开发工具/文件类型识别

## 证据(README 行号)

> L3: This is a Java library that includes Google's magika.
> L17: We provide a simple API to the ONNX model for classification.

## 星数曲线

```mermaid
xychart-beta
    title "ardoco/magika 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-11-30 16 → 2026-12-29 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a85e5352e200` · [字段定义](../../DATASET.md)*
