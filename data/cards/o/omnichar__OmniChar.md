# omnichar/OmniChar

⭐ 642 · Python · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/omnichar/OmniChar) · [官网](https://www.omnichar.org) · 组织维护

**角色 LoRA/LoKr 训练与生成工作室：一次构建角色多模型复用**

以 Python 包形式提供的 Web 工作室，内置 LoRA 与 LoKr 训练器，支持 9 个图像与视频模型的训练与生成，并覆盖 Krea 2、Ideogram 4.6、MOSS-Image 的全量微调。核心机制是把面部、身体、服装与语音打包进一个可移植的 .char 文件，ComfyUI 与 SwarmUI 节点读取同一文件，每个生成结果附 0-100 的连续性评分。自动打标用 Florence-2 或 BLIP；无 GPU 时可用 Omnichar Cloud，并提供 MCP server。硬件表标注部分平台为未验证状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 LoRA/LoKr 训练器，覆盖 9 个图像与视频模型，含全量微调支持
- 一个 .char 文件打包角色要素，ComfyUI/SwarmUI 节点读取同一文件
- 每个生成结果附连续性评分，视频含声音
- 安装脚本按 GPU compute capability 自动选择匹配的 CUDA PyTorch 构建

## 适用场景

- 用一两张照片训练角色 LoRA，在多个模型间保持人物一致
- 在 ComfyUI 工作流中复用本地构建的角色文件
- 无 GPU 时通过云端训练角色 LoRA

## 场景标签

`图像生成` `视频生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L3: **Train character LoRAs and LoKrs across models, packaged as one .char.**
> L28: - **LoRA training** on 9 models, image & video. Ideogram 4.6 trains on a 6GB card.
> L36: - **Omnichar Cloud** trains without a GPU, & an MCP server lets Claude drive your characters.

## 星数曲线

```mermaid
xychart-beta
    title "omnichar/OmniChar 星数(近 6 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 632 --> 643
    line [633, 634, 637, 640, 642, 642]
```

2026-12-23 633 → 2027-01-02 642（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `9b8a1dc4c802` · [字段定义](../../DATASET.md)*
