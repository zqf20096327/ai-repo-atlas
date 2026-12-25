# omnichar/OmniChar

⭐ 634 · Python · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/omnichar/OmniChar) · [官网](https://www.omnichar.org) · 组织维护

**为创作者提供角色 LoRA 训练与跨模型生成的本地训练工作室**

将角色一致性封装为一个可移植的 .char 文件（含面部、身体、服装与语音指纹），支持在内置训练器中对 8 个图像与视频模型训练 LoRA，部分模型支持全量微调；每次生成返回 0-100 的连续性评分以量化角色漂移。可在本地 GPU 运行 Web UI，也可用 ComfyUI/SwarmUI 节点读取同一 .char 文件，或使用云端训练与托管模型（API Nodes）。支持 NVIDIA CUDA、AMD ROCm 与 Apple Silicon 路径，无 GPU 时可走 CPU 模式（速度慢）或使用 Omnichar Cloud。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 LoRA 训练器，支持 8 个图像/视频模型，Ideogram 4.6 可在 6GB 显卡训练
- .char 单文件封装角色参考与身份指纹，ComfyUI/SwarmUI 可读取同一文件
- 自动打标（Florence-2/BLIP）、checkpoint 并排评分与连续性评分机制
- MCP server 允许 Claude 调用角色；提供 Omnichar Cloud 免 GPU 训练

## 适用场景

- 从一两张照片构建角色，在多个模型间保持同一人物形象
- 在本地 GPU 上为自己的图片或短视频片段训练角色 LoRA
- 在 ComfyUI 工作流中复用已在别处构建的角色文件
- 无 GPU 时通过云端完成 LoRA 训练

## 场景标签

`图像生成` `视频生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L28: - **LoRA training** on 8 models, image & video. Ideogram 4.6 trains on a 6GB card.
> L35: - **Omnichar Cloud** trains without a GPU, & an MCP server lets Claude drive your characters.

## 星数曲线

```mermaid
xychart-beta
    title "omnichar/OmniChar 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 632 --> 635
    line [633, 634, 634]
```

2026-12-23 633 → 2026-12-25 634（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `71706b5474b2` · [字段定义](../../DATASET.md)*
