# omnichar/OmniChar

⭐ 642 · Python · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/omnichar/OmniChar) · [官网](https://www.omnichar.org) · 个人维护

**给图像/视频创作者的角色一致性 LoRA 训练与生成工作台**

以 Python 包与源码方式提供的本地 Web UI：内置 LoRA 训练器，支持对 9 个图像与视频扩散模型做角色训练与生成，将角色（脸、身体、服装、声音）打包为可携带的 .char 文件，并在 ComfyUI/SwarmUI 中读取同一文件；自动打标用 Florence-2 或 BLIP，快照对比与连续性打分用于挑选训练步数。支持无 GPU 时使用 Omnichar Cloud 云训练，并提供 MCP server 让 Claude 调用角色。安装需 Python 3.11+，NVIDIA/AMD/Apple Silicon/CPU 各有支持状态差异。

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

- 内置 LoRA 训练器，覆盖 9 个图像与视频模型及部分全量微调
- .char 单文件保存角色参考与身份指纹，ComfyUI/SwarmUI 共用
- 自动打标（Florence-2/BLIP）、快照并排评分与连续性分数
- 提供云端训练入口与 MCP server 接入 Claude

## 适用场景

- 在自己的 GPU 上为 FLUX/Qwen-Image 等模型训练角色 LoRA
- 在 ComfyUI 工作流中复用同一角色做多镜头生成
- 训练带声音的视频角色并追踪连续性漂移
- 无本地 GPU 时改用云端训练角色

## 场景标签

`图像生成` `视频生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L28: - **LoRA training** on 9 models, image & video. Ideogram 4.6 trains on a 6GB card.
> L30: - **Characters:** one `.char` file holds the face, body, clothes & voice, & every take gets a continuity score.
> L34: - **ComfyUI & SwarmUI** read the same `.char`.

## 星数曲线

```mermaid
xychart-beta
    title "omnichar/OmniChar 星数(近 6 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 632 --> 643
    line [633, 634, 637, 640, 642, 642]
```

2026-12-23 633 → 2027-01-01 642（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `59d7b4313e77` · [字段定义](../../DATASET.md)*
