# Pixfanthav/Kengine

⭐ 7 · C · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/Pixfanthav/Kengine) · 个人维护

**在骁龙 Hexagon NPU 上运行扩散与文本模型的推理引擎**

Kroma Android 应用的推理引擎，在骁龙手机的 Hexagon NPU（HMX/HVX）上以 fp16 或 INT8 计算扩散与文本模型，权重从手机存储逐块读取。支持的模型包括多个 DiT 图像模型、SDXL、Real-ESRGAN 超分与 YuE2 音频模型；支持 LoRA/LoKr/DoRA 运行时应用。定位为专为 Kroma 所带模型编写的引擎而非通用运行时。构建需 Android NDK r28、Zig 与 Python 3，无需 Hexagon SDK。GPL-3.0 许可并附 DSP 系统库链接豁免，模型权重不在本仓库内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 Hexagon NPU HMX/HVX 上以 fp16 或 INT8（W8A8）计算，不依赖厂商 AI 运行时或 SDK
- 支持 SDXL、FLUX.2、Krea 2、MOSS-Image、Real-ESRGAN、YuE2 等模型
- LoRA、LoKr、DoRA 可运行时应用或烘焙进权重副本
- 按 v73/v75/v79/v81 四种 Hexagon 架构分别构建 DSP 库

## 适用场景

- 在骁龙 8 Gen 2 及以上手机上本地运行 DiT/UNet 图像生成模型
- 在设备端执行 Real-ESRGAN x4 图像超分
- 在 NPU 上运行 YuE2 音频生成流程

## 场景标签

`推理引擎` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: The inference engine of the Kroma Android app. It computes in fp16 or INT8 on the Hexagon NPU (HMX and HVX) of Snapd
> L5: The inference engine of the Kroma Android app. It computes in fp16 or INT8 on the Hexagon NPU (HMX and HVX) of Snapd

## 星数曲线

```mermaid
xychart-beta
    title "Pixfanthav/Kengine 星数(近 6 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-19", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 8
    line [3, 4, 5, 6, 7, 7]
```

2026-12-13 3 → 2026-12-26 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `9a63112b8785` · [字段定义](../../DATASET.md)*
