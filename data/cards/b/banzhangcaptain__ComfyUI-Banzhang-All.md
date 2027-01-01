# banzhangcaptain/ComfyUI-Banzhang-All

⭐ 298 · Python · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/banzhangcaptain/ComfyUI-Banzhang-All) · [官网](https://space.bilibili.com/15838129) · 个人维护 · 中文 README

**中文用户的 ComfyUI 插件包：用 MiniMax H3 做视频生成**

面向 ComfyUI 的中文自定义节点包，围绕 MiniMax H3 模型组织视频生成流程。提供"三采"工作流（在 6GB 显存 GPU 上生成高清视频）、多段无缝续接、Director Studio、AI Producer Hub、定帧漂移控制与显存管理，并附带换脸（SAM3 跟踪）、超分、插帧、WebGL2 调色等节点。安装方式为将仓库放入 ComfyUI/custom_nodes 目录并重启；模型权重与 NVIDIA 专有引擎不随仓库分发，需按各自许可获取，缺失时相关节点不启用。仓库采用 GPL-3.0-or-later 许可。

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

- 三采（three-pass）工作流，声明可在 6GB 显存 GPU 上生成高清视频
- 多段无缝续接、Director Studio 脚本编辑与参考素材管理一体化工作流
- Omni Model Loader 单节点加载 UNet/CLIP/视频 VAE/音频 VAE 并自动路由兼容性
- 提供 3 个现成 workflow JSON（标准三采、Tela 引擎、ACE Music 一键流程）

## 适用场景

- 在低显存消费级 GPU 上用 MiniMax H3 生成视频
- 制作多段连续的短剧、MV 或广告视频
- 对生成视频做换脸、超分与插帧后处理

## 场景标签

`视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5: A Chinese-language ComfyUI custom node pack for video generation with the MiniMax H3 model. Built around the "three-
> L7: Includes multi-segment continuation, Director Studio, the AI Producer Hub, pin-frame drift control, VRAM management,
> L85: - New: **3DGS one-click portrait reconstruction** — zero-compile pure-CUDA Gaussian splatting from a portrait or tu

## 星数曲线

```mermaid
xychart-beta
    title "banzhangcaptain/ComfyUI-Banzhang-All 星数(近 8 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 237 --> 303
    line [242, 275, 283, 284, 287, 289, 295, 298]
```

2026-12-23 242 → 2027-01-01 298（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `7c619fdd8b9d` · [字段定义](../../DATASET.md)*
