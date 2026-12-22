# Shai7net/forge-studio

⭐ 9 · Python · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/Shai7net/forge-studio) · 个人维护

**为 8 GB 显卡 Windows PC 打造的一体化 AI 图像视频工作室**

基于 Stable Diffusion WebUI Forge 的 Windows 桌面应用，整合图像生成（FLUX 3、FIBO 2.0、SDXL、SD 1.5）与三套视频引擎（Wan 2.2、LTX 2.3、MiniMax-H3），并附时间线视频编辑器、角色一致性工作流、对话口型、Deforum/AnimateDiff 动画、360 世界构建与多语言提示词改写（经 llama.cpp 本地运行）。提供 Pinokio 一键安装与自带的 install.bat 安装器，自带 Python 环境、按需下载模型，针对 8 GB 显存做了 int8、模型块流式与分块解码优化；目前为首个实验版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 三套视频引擎：Wan 2.2（含 Ingredients to Video/换角色）、LTX 2.3（带声音）、MiniMax-H3
- 面向 8 GB 显卡：int8 引擎、模型块流式、分块解码
- 内置时间线编辑器（224 转场、28 特效），生成结果可拖入剪辑
- 任意语言输入的提示词改写与完整希伯来语界面翻译

## 适用场景

- 在 8 GB 显存的 PC 上生成图像与文生/图生视频
- 围绕角色表生成一致的系列角色并串成故事板分镜
- 生成、延长、重绘镜头并在同一窗口完成时间线剪辑
- 用任何语言写提示词并自动转为面向所选模型的英文提示

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **An all-in-one AI image and video studio for Windows PCs with 8 GB graphics cards.**
> L4: Built on Stable Diffusion WebUI Forge (A1111), with FLUX 3, FIBO 2.0, SDXL and SD 1.5, Wan 2.2, LTX 2.3 and MiniMax-
> L29: |**Video generation**|**Video Studio** with three engines. **Wan 2.2 14B**: text/image/first-and-last-frame video, 

## 星数曲线

```mermaid
xychart-beta
    title "Shai7net/forge-studio 星数(近 8 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 10
    line [3, 4, 5, 6, 7, 8, 9, 9]
```

2026-12-05 3 → 2026-12-22 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `dda09b9e8fbd` · [字段定义](../../DATASET.md)*
