# dariyooo/DaKanji-Single-Kanji-Recognition

⭐ 68 · Python · MIT · 推送 2026-11-01 · [GitHub](https://github.com/dariyooo/DaKanji-Single-Kanji-Recognition) · 个人维护

**识别日文手写/印刷单字的 CNN 模型与训练流水线**

小型 CNN 模型，输入任意尺寸灰度图，输出日文字符（汉字/平假名/片假名）的概率。仓库提供完整训练流水线：PyTorch 自定义训练循环、MLflow 实验跟踪、PT2E QAT 量化、ONNX 与 ExecuTorch 导出，并附多骨干架构对比与量化基准结果。预处理（缩放、灰度化）内置于模型。数据目录按语言无关的类别结构组织，可用自建数据训练其他文字。供需要离线字符识别能力的应用开发者集成使用，MIT 许可并要求署名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- <3MB 量化模型，CPU 端亚毫秒级延迟
- 预处理内置于模型，接受任意尺寸灰度/RGB 输入
- 支持 ONNX / ExecuTorch / CoreML / XNNPACK 多后端导出
- 流水线语言无关，可用自建数据训练其他文字

## 适用场景

- 为日文学习类应用集 成手写单字识别
- 训练自己语言文字的单字识别模型
- 在移动/嵌入式设备上离线运行字符识别

## 场景标签

`OCR` `模型量化` · 领域:感知与多模态

## 证据(README 行号)

> L3: A small, fast CNN that takes a **(grayscale) image of any size** and returns character probabilities.
> L4: Recognize a single handwritten or printed Japanese character (**Kanji, Hiragana, or

## 星数曲线

```mermaid
xychart-beta
    title "dariyooo/DaKanji-Single-Kanji-Recognition 星数(近 4 点)"
    x-axis ["2026-10-28", "2026-11-08", "2026-11-18", "2026-11-30"]
    y-axis "stars" 63 --> 69
    line [64, 67, 68, 68]
```

2026-10-28 64 → 2026-11-30 68（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e04d194c45d7` · [字段定义](../../DATASET.md)*
