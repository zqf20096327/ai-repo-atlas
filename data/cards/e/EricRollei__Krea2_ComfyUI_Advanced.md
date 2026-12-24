# EricRollei/Krea2_ComfyUI_Advanced

⭐ 30 · Python · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/EricRollei/Krea2_ComfyUI_Advanced) · 个人维护

**ComfyUI 自定义节点包：运行 Krea2 图像生成模型的全流程节点**

面向 ComfyUI 的 Krea2 模型自定义节点集合，直接加载 Hugging Face Krea2Pipeline 权重运行文本到图像、多阶段渐进高分辨率生成、2× 放大解码、图像到图像（控制、风格、修补/外扩、指令编辑）与参考图语义条件（经 Qwen3-VL 视觉路径）。内置多种自研流匹配采样器、逐阶段 LoRA 权重、参数扫描系统与 JSON 预设保存/复现。不依赖其他节点包；需较新的 diffusers/transformers 构建与 Krea2 权重文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持最多 3 阶段渐进高分辨率生成，逐阶段可配置采样器与调度
- 1-3 张参考图经 Qwen3-VL 视觉路径做语义风格/内容条件
- 自定义流匹配采样器（res_2m、deis_3m 等 13 种）逐阶段可选
- Sweep Plan 节点运行参数网格扫描并输出对比表与可复现 PNG

## 适用场景

- 在 ComfyUI 中用 Krea2 Raw/Turbo 生成高分辨率图像
- 以参考图做风格/内容条件驱动的图像生成
- 批量扫描采样器、步数与 LoRA 组合以刻画 checkpoint 行为

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: Self-contained ComfyUI custom nodes for **Krea 2** - Krea AI's open-weight,
> L7: image-to-image suite (control, style, inpaint/outpaint, instruction edits) plus
> L98: These nodes drive the **genuine Hugging Face `Krea2Pipeline`** directly (see

## 星数曲线

```mermaid
xychart-beta
    title "EricRollei/Krea2_ComfyUI_Advanced 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-20", "2026-12-24"]
    y-axis "stars" 22 --> 31
    line [23, 24, 25, 26, 27, 28, 29, 30, 30]
```

2026-11-25 23 → 2026-12-24 30（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `b6c5256d1b4f` · [字段定义](../../DATASET.md)*
