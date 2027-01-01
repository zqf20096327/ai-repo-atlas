# mamad8c/ComfyUI-MAGI2-Mamad

⭐ 31 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/mamad8c/ComfyUI-MAGI2-Mamad) · [官网](https://mamad8c.github.io/ComfyUI-MAGI2-Mamad/) · 个人维护

**在 24GB 显卡上运行 MAGI-2 文生视频（含声音）的 ComfyUI 节点**

将 Sand.ai 的 MAGI-2 文本生成视频（含声音）模型封装为一套 ComfyUI 自定义节点，可在消费级 PC 上运行：模型权重保留在 SSD 上按步读取，专家按 1/2/4-bit 量化逐步选择，节点按显卡、内存与片段尺寸自动规划内存。提供 Windows 安装脚本与 Linux 安装器、模型权重自动下载、主工作流及多场景工作流（图生视频、续写、多场景、精修到 1920×1088 等）。需 NVIDIA RTX 30/40/50 显卡（8GB 起）、32GB 内存、NVMe SSD 与新驱动；仅限非商业用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 整套 MAGI-2 在单张 24GB 卡 + 32GB 内存上运行
- 权重按 1/2/4-bit 逐专家量化，模型驻留 SSD 按步读取
- 安装脚本自动定位 ComfyUI 并下载匹配的权重
- 工作流覆盖 30 秒生成、图片驱动、续写、精修、配声等场景

## 适用场景

- 在本地 RTX 显卡上从文字生成带声音的视频
- 用自己的人物图片生成会说话/唱歌的片段
- 对已生成的片段续写、局部修改或精修到 1080p

## 场景标签

`视频生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L5: MAGI-2 turns a text into a video with sound. These ComfyUI nodes run the whole model on your PC, optimized for small
> L13: - An RTX 30, 40 or 50, or a workstation card of these generations, with 8 GB or more. Or a rented one
> L17: - ComfyUI 0.50 or newer, with PyTorch for CUDA 12.8 or newer

## 星数曲线

```mermaid
xychart-beta
    title "mamad8c/ComfyUI-MAGI2-Mamad 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 12 --> 32
    line [13, 31]
```

2026-12-31 13 → 2027-01-01 31（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `18ccf47fe238` · [字段定义](../../DATASET.md)*
