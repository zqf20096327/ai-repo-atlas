# modelscope/DiffSynth-ComfyUI

⭐ 23 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/modelscope/DiffSynth-ComfyUI) · 组织维护 · 中文 README

**在 ComfyUI 中以节点方式运行 DiffSynth-Studio 图像/视频/音频生成**

DiffSynth-ComfyUI 是 DiffSynth-Studio 的 ComfyUI 自定义节点插件，将后者的模型配置、量化、LoRA 与推理管线接入 ComfyUI 节点界面。提供配置、加载器、推理、LoRA 四类节点，支持四级显存管理策略与 bitsandbytes NF4/FP4 量化，附大量预置工作流 JSON 覆盖图像、视频、音频生成与编辑模型。前提是已安装 ComfyUI；量化功能需额外安装 extras。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入 DiffSynth-Studio 的模型配置、量化、LoRA 与推理管线
- 四级显存管理策略节点（offload/onload/preparing/computation）与 VRAM Limit 节点
- 支持 bitsandbytes NF4/FP4 等量化方案及分模块混合量化
- 预置工作流覆盖图像生成/编辑、视频、音视频与音乐生成

## 适用场景

- 在 ComfyUI 中用节点工作流做文生图与图像编辑
- 搭建文生视频、音视频与音乐生成流程
- 显存有限时通过量化与分级显存策略运行大模型
- 在流水线中串联加载多个 LoRA 权重

## 场景标签

`图像生成` `视频生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L3: A ComfyUI custom node plugin for the open-source framework DiffSynth-Studio. It integrates DiffSynth-Studio's model 
> L3: A ComfyUI custom node plugin for the open-source framework DiffSynth-Studio. It integrates DiffSynth-Studio's model 

## 星数曲线

```mermaid
xychart-beta
    title "modelscope/DiffSynth-ComfyUI 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-23", "2026-12-24"]
    y-axis "stars" 12 --> 24
    line [13, 14, 15, 16, 17, 20, 21, 23, 23]
```

2026-11-25 13 → 2026-12-24 23（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `fa8aefef0a5d` · [字段定义](../../DATASET.md)*
