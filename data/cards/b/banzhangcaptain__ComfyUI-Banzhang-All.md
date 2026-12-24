# banzhangcaptain/ComfyUI-Banzhang-All

⭐ 275 · Python · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/banzhangcaptain/ComfyUI-Banzhang-All) · [官网](https://space.bilibili.com/15838129) · 个人维护 · 中文 README

**ComfyUI 插件：MiniMax H3 视频生成与剪辑增强**

面向 ComfyUI 用户的 MiniMax H3 视频生成自定义节点包，中文界面。核心机制是"三采"工作流，声称在 6GB 显存 GPU 上产出高清视频；功能含多段无缝续接、Director Studio、AI Producer Hub、Omni Model Loader、显存预算管理、换脸、超分与 RIFE 插帧。模型权重与专有引擎不随仓库分发，需按各自许可另行获取，缺失时相关节点不生效。安装方式为放入 ComfyUI/custom_nodes 目录后完整重启。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三采工作流面向 6GB 显存 GPU 的高清视频生成
- 多段无缝续接与音频/多图驱动一键 MV
- 换脸、超分、RIFE 插帧、深度估计等视频后处理节点
- Omni Model Loader 单节点加载 UNet/CLIP/双 VAE，支持 LoRA int8/NF4 量化

## 适用场景

- 在 ComfyUI 中用 MiniMax H3 生成视频并续接多段内容
- 音频或多图驱动一键制作 MV
- 低显存环境下跑三采高清视频生成
- 对生成视频做换脸、超分与插帧处理

## 场景标签

`视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5: A Chinese-language ComfyUI custom node pack for video generation with the MiniMax H3 model. Built around the "three-
> L44: - **MiniMax H3 model weights** (MiniMax H3 Community License, with territory and revenue restrictions), **NVIDIA VF
> L20: 1. Put this repository into `ComfyUI/custom_nodes/ComfyUI-Banzhang-All`.

## 星数曲线

```mermaid
xychart-beta
    title "banzhangcaptain/ComfyUI-Banzhang-All 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 239 --> 278
    line [242, 275]
```

2026-12-23 242 → 2026-12-24 275（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `eb8fe0f29cfc` · [字段定义](../../DATASET.md)*
