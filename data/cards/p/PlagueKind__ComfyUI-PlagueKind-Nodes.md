# PlagueKind/ComfyUI-PlagueKind-Nodes

⭐ 236 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/PlagueKind/ComfyUI-PlagueKind-Nodes) · 个人维护

**为 ComfyUI 提供 MiniMax H3 视频工作流与图像/遮罩处理的自定义节点包**

一组 ComfyUI 自定义节点，覆盖统一图像/遮罩缩放（多种缩放模式、长宽比预设、中心裁剪、divisible-by 约束）、可视化 BBox 裁剪、10 槽 LoRA 堆叠加载器（支持 LTX 音视频分支与 MiniMax H3 按模态拆分）、RefMod 加载器、多文件媒体加载器与 Bundle 传入传出节点；另提供基于 ComfyUI 原生模块的 H3 参考图/视频到视频组合提示编码节点、静态图变体和块稀疏注意力（SLA）补丁。除标准 ComfyUI 安装外无外部依赖，可选部分缺失时以警告降级而非阻断启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一图像与遮罩几何变换管线，支持总像素、长边等多种缩放模式
- LoRA 加载栈支持 LTX 音视频分支与 MiniMax H3 四模态强度拆分
- 块稀疏注意力节点可调稀疏率、块大小与稠密步
- 可选组件缺失时记录警告并降级，不阻断启动

## 适用场景

- 在 ComfyUI 中搭建 MiniMax H3 参考图/视频生成工作流
- 图像修复与合成时保证遮罩与图像缩放对齐
- 多 LoRA 叠加并按视频/音频/文本模态分别控制强度
- 在节点上直接拖拽裁剪并复用裁剪框坐标

## 场景标签

`视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: ComfyUI custom nodes for MiniMax H3 (and general) video workflows: unified image/mask resizing and visual crop tools
> L176: Built directly on ComfyUI's own `comfy_extras.nodes_minimax_h3` module — the same helpers the native H3 nodes use 

## 星数曲线

```mermaid
xychart-beta
    title "PlagueKind/ComfyUI-PlagueKind-Nodes 星数(近 15 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-20"]
    y-axis "stars" 220 --> 237
    line [221, 222, 223, 225, 226, 228, 229, 230, 231, 232, 233, 234, 235, 236, 236]
```

2026-11-21 221 → 2026-12-20 236（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `cd80e490d3c0` · [字段定义](../../DATASET.md)*
