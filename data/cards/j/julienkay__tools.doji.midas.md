# julienkay/tools.doji.midas

⭐ 65 · C# · MIT · 推送 2026-12-02 · [GitHub](https://github.com/julienkay/tools.doji.midas) · 组织维护

**Unity 开发者在设备端用 MiDaS 从单张图估计深度**

一个 Unity 包（tools.doji.midas），将 Intel ISL 的 MiDaS 单目深度估计模型通过 Unity Inference Engine（Sentis）在设备端运行：输入一张图像，输出深度图。提供 OpenUPM 包管理器安装与 C# API（FromPretrainedAsync / EstimateDepth），首次运行时由 AI Model Hub 从 julienkay/sentis-MiDaS 下载模型，示例覆盖单图、网络摄像头与视频输入，共提供 11 个 MiDaS 模型变体（v2.1 Small 至 DPT BEiT Large）可选。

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

- 单张图像输入、深度图输出的设备端推理
- 提供 11 个 MiDaS 模型变体，通过名称加载（ONNX 格式）
- 示例覆盖图像、网络摄像头与视频的深度估计
- 经 OpenUPM 分发的 Unity 包，含 EditMode 测试工程

## 适用场景

- 在 Unity 项目中对单张图片生成深度图
- 对摄像头或视频流做实时深度估计
- 按性能/精度需求切换不同 MiDaS 模型变体

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: Depth estimation from a single image in Unity, with the MiDaS models of Intel ISL, on-device with Unity Inference En
> L28: var midas = await Midas.FromPretrainedAsync();
> L29: midas.EstimateDepth(texture);

## 星数曲线

```mermaid
xychart-beta
    title "julienkay/tools.doji.midas 星数(近 3 点)"
    x-axis ["2026-11-10", "2026-12-05", "2026-12-09"]
    y-axis "stars" 64 --> 67
    line [66, 65, 65]
```

2026-11-10 66 → 2026-12-09 65（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d2d2f4a6236c` · [字段定义](../../DATASET.md)*
