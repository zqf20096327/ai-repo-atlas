# qualcomm/ai-hub-models

⭐ 1,286 · Python · BSD-3-Clause · 推送 2026-12-11 · [GitHub](https://github.com/qualcomm/ai-hub-models) · [官网](https://aihub.qualcomm.com/models) · 组织维护

**为开发者提供经优化、可部署到 Qualcomm 设备的 ML 模型合集**

Qualcomm AI Hub Models 是面向 Qualcomm 设备部署的机器学习模型集合，按生成式 AI（文本/图像生成）与计算机视觉（分类、编辑、超分、分割等）类别组织。通过 qai-hub-models CLI 浏览目录、下载 tflite/ONNX 等可部署资产；结合 Qualcomm AI Hub Workbench 云端托管设备完成量化、编译、性能分析与数据集评估；提供带前后处理的 Python 示例应用与端到端 demo。导出与评估需配置 Qualcomm ID 与 API token，部分旧芯片 NPU 不支持 fp16。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 支持浏览目录、查看性能/数值评估结果并下载可部署资产
- 经 AI Hub Workbench 在云端真实设备上编译、量化与 profile
- 支持 AI Engine Direct、LiteRT、ONNX 三类端侧运行时
- 模型覆盖 LLM/VLM、图像生成、分类、超分、分割等类别

## 适用场景

- 将模型编译并量化后部署到 Snapdragon 手机或 IoT 平台
- 在云端托管的高通真机上评估模型精度与时延
- 下载 tflite/ONNX 格式资产集成到端侧应用

## 场景标签

`图像生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L8: The Qualcomm® AI Hub Models are a collection of
> L9: state-of-the-art machine learning models optimized for deployment on Qualcomm® devices.
> L21: Choose the package that fits your use case (both provide the `qai-hub-models` command-line interface):

## 星数曲线

```mermaid
xychart-beta
    title "qualcomm/ai-hub-models 星数(近 20 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1259 --> 1288
    line [1261, 1262, 1263, 1264, 1265, 1267, 1269, 1270, 1272, 1270, 1273, 1277, 1278, 1280, 1282, 1283, 1284, 1285, 1286, 1286]
```

2026-11-13 1,261 → 2026-12-12 1,286（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `69493b258ad4` · [字段定义](../../DATASET.md)*
