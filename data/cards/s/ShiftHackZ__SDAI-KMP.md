# ShiftHackZ/SDAI-KMP

⭐ 1,315 · Kotlin · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/ShiftHackZ/SDAI-KMP) · [官网](https://sdai.moroz.cc) · 组织维护

**Android/iOS 端 Stable Diffusion 图像生成客户端，接入自托管与托管服务**

Kotlin Multiplatform 编写的开源 AI 图像生成客户端，支持 Android 与 iOS。可连接用户自托管的 AUTOMATIC1111、SwarmUI、Easy Diffusion、OpenAI 兼容图像服务器，以及 AI Horde、Hugging Face、OpenAI、Stability AI、Fal.ai 等托管 API，并在受支持设备上提供端侧离线生成（ONNX、MediaPipe、stable-diffusion.cpp SDXL、Core ML、PrismML Bonsai 等）。提供 txt2img/img2img/inpaint、本地图库、放大与端侧基准测试。Android 分 playstore/full/foss 三种构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一应用接入 10+ 远程图像生成后端与多种端侧运行时
- Android ONNX/MediaPipe/stable-diffusion.cpp 与 iOS Core ML 端侧离线生成
- 端侧基准测试评估设备适配后推荐本地生成设置
- txt2img/img2img/inpaint、放大、本地图库与 zip 导出

## 适用场景

- 手机上连接自己的 AUTOMATIC1111 服务器出图
- 没有网络或注重隐私时用端侧模型离线生成
- 用 AI Horde 众包算力免费生成图像

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L18: SDAI is an independent, open-source AI image generation client for Android and iOS. It brings self-hosted AUTOMATIC
> L63: |Provider / backend|What it connects to|iOS|Android `playstore`|Android `full`|Android `foss`|Notes|

## 星数曲线

```mermaid
xychart-beta
    title "ShiftHackZ/SDAI-KMP 星数(近 19 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 1292 --> 1316
    line [1294, 1297, 1298, 1296, 1295, 1296, 1299, 1300, 1301, 1303, 1305, 1306, 1308, 1310, 1311, 1312, 1313, 1314, 1314]
```

2026-11-18 1,294 → 2026-12-17 1,314（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `e72eb3810b66` · [字段定义](../../DATASET.md)*
