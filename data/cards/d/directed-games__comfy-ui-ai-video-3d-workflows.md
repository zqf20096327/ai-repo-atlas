# directed-games/comfy-ui-ai-video-3d-workflows

⭐ 3 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/directed-games/comfy-ui-ai-video-3d-workflows) · [官网](https://directedgames.com/build/) · 组织维护

**面向游戏开发的本地 ComfyUI 工作流合集：图像、视频与 3D 资产生成**

Directed Games 发布的一组 ComfyUI 工作流，覆盖三类任务：Ideogram 4.6 Dev 文生图与多参考编辑；音频/音乐驱动的 AI 视频（对话口型、演唱、舞蹈、动作迁移、重打光、TTS）；以及从参考视图生成 PBR GLB 游戏资产（Pixal3D/TRELLIS.2 + UltraShape，附 Blender 修型、重拓扑与 QA 脚本）。模型权重开放，可在单张 RTX 4090（24 GB VRAM、64 GB RAM）本地运行；每个工作流附带 API 格式图与 pipeline.json 索引，供配套工具调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 20 个开箱工作流：文生图/编辑、口型对话、演唱舞蹈、动作迁移、重打光、TTS
- 3D 资产管线：多视图生成、BiRefNet 遮罩、MikkTSpace 切线导出与 GLB QA 校验
- Blender 重拓扑脚本自动选择 OPTIX/CUDA GPU 烘焙
- workflows/api/ 下提供 API 格式图，经 pipeline.json 供配套工具索引

## 适用场景

- 为游戏项目批量生成 3D 资产并做重拓扑与质检
- 本地生成带口型同步的角色对话视频
- 生成概念图、正交三视图用于 3D 建模参考

## 场景标签

`图像生成` `语音合成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: Production ComfyUI workflows from Directed Games for **AI image generation/editing (Ideogram 4.6 Dev)**, **AI video*
> L11: ### Image generation & editing (Ideogram 4.6 Dev)
> L52: ### 3D game assets (reference views -> PBR GLB)

## 星数曲线

```mermaid
xychart-beta
    title "directed-games/comfy-ui-ai-video-3d-workflows 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `485b71908b85` · [字段定义](../../DATASET.md)*
