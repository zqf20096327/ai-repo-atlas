# daniandtheweb/sd.cpp-webui

⭐ 184 · Python · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/daniandtheweb/sd.cpp-webui) · 个人维护

**为本地 stable-diffusion.cpp 提供轻量 Gradio 图像/视频生成界面**

基于 Gradio 的 stable-diffusion.cpp 网页界面，主要作为该推理后端的命令生成器，支持文生图与视频生成的多数参数，附带图像画廊、生成元数据读取、模型管理（浏览/重命名/删除）与可选登录保护。依赖极少（核心仅 Gradio，无需 PyTorch）。通过 git clone 获取源码，并需自行编译或下载 stable-diffusion.cpp 二进制放入主目录运行；可选扩展机制增加 Civitai 下载、rembg 抠图、OpenPose 姿态提取与分块放大等工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 核心依赖仅 Gradio，无需 PyTorch
- 支持 stable-diffusion.cpp 的大部分功能及 SD/FLUX/Wan2.x/Qwen Image 等多类模型
- 内置图像画廊、元数据读取与模型管理
- 可选扩展：Civitai 模型下载、rembg 掩码、OpenPose 姿态、分块放大

## 适用场景

- 在本地浏览器界面用 stable-diffusion.cpp 做文生图/视频生成
- 管理本地各类型生成模型文件
- 通过扩展从 Civitai 下载模型并做抠图、姿态控制与放大

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **sd.cpp-webui** is a simple, lightweight Gradio-based web interface for stable-diffusion.cpp.
> L5: Designed to run local AI text-to-image and video generation models without heavy dependencies, this program acts pri

## 星数曲线

```mermaid
xychart-beta
    title "daniandtheweb/sd.cpp-webui 星数(近 10 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-06", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30"]
    y-axis "stars" 175 --> 185
    line [176, 177, 178, 179, 180, 181, 182, 183, 184, 184]
```

2026-12-01 176 → 2026-12-30 184（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `2a59fb95cc34` · [字段定义](../../DATASET.md)*
