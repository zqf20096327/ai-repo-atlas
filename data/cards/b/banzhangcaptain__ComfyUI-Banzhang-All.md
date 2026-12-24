# banzhangcaptain/ComfyUI-Banzhang-All

⭐ 283 · Python · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/banzhangcaptain/ComfyUI-Banzhang-All) · [官网](https://space.bilibili.com/15838129) · 个人维护 · 中文 README

**面向视频创作者的 MiniMax H3 ComfyUI 视频生成节点包**

中文界面的 ComfyUI 自定义节点包，围绕 MiniMax H3 模型的视频生成，核心是"三采"工作流：分三遍采样以在 6GB 显存显卡上输出高清视频。提供多段无缝续接、Director Studio 导演台、音频驱动与多图驱动一键 MV、SAM3 跟踪多角色换脸、超分与 RIFE 插帧等节点，配套显存预算管理与 WebGL2 实时调色。模型权重不随仓库分发，需按 MiniMax H3 Community License 自行获取。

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

- 三采工作流支持 6GB 显存运行高清视频生成
- SAM3 跟踪的多角色换脸节点，支持音频驱动模式
- Omni Model Loader 单节点加载 UNet/CLIP/视频与音频 VAE
- 提供三个即用工作流 JSON（标准三采/Tela/ACE Music 一键）

## 适用场景

- 在低显存消费级显卡上跑 MiniMax H3 视频生成
- 制作多段无缝续接的长视频或音乐 MV
- 对生成视频做换脸、超分与插帧后处理

## 场景标签

`视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5: A Chinese-language ComfyUI custom node pack for video generation with the MiniMax H3 model. Built around the "three-
> L7: Includes multi-segment continuation, Director Studio, the AI Producer Hub, pin-frame drift control, VRAM management,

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5923e28f0f8f` · [字段定义](../../DATASET.md)*
