# slmonker/ComfyUI-MOSS-Merge-Presets

⭐ 82 · Python · MIT · 推送 2026-11-09 · [GitHub](https://github.com/slmonker/ComfyUI-MOSS-Merge-Presets) · 个人维护 · 中文 README

**ComfyUI 中合并 MOSS-Image Base+SFT 模型的自定义节点**

面向 ComfyUI 的社区自定义节点，用于将 MOSS-Image Base 与 SFT 扩散模型按预设或逐层权重合并。提供 Base-preserve、Balanced、SFT-detail 三个预设、暴露全部 51 个合并组件的 Custom 模式、42 个 DiT block 的逐层控制，以及显示 strength 缩放后有效权重的 merge_info 读数。支持 int8c/convrot 量化模型合并，兼容 ComfyUI 原生 MOSS-Image 加载与采样链路；除 ComfyUI 本身外无额外 Python 依赖。非官方项目，不含模型权重。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键三种预设合并，Custom 模式暴露全部 51 个组件
- 42 个 DiT block 逐层权重控制与 merge_info 实时读数
- 支持 int8c/convrot 量化 Base+SFT 合并并保留量化布局
- 兼容 ComfyUI 原生 MOSS-Image 加载链与 ModelSave/LoRA 节点

## 适用场景

- 在 ComfyUI 中合并 MOSS-Image Base 与 SFT 并直接采样生成图像
- 按预设或逐层权重微调构图保留与文字/细节表现
- 保存合并后的扩散模型供后续加载使用

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L8: A ComfyUI custom node for merging **MOSS-Image Base** and **SFT** with reproducible presets or full per-layer contro
> L34: - Per-layer control over all 42 MOSS-Image DiT blocks.
> L38: - Compatible with the native ComfyUI MOSS-Image loader and sampling chain.

## 星数曲线

```mermaid
xychart-beta
    title "slmonker/ComfyUI-MOSS-Merge-Presets 星数(近 21 点)"
    x-axis ["2026-10-26", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-29", "2026-11-30"]
    y-axis "stars" 16 --> 88
    line [22, 33, 38, 44, 51, 54, 56, 69, 70, 71, 72, 73, 74, 76, 78, 77, 78, 80, 81, 82, 82]
```

2026-10-26 22 → 2026-11-30 82（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e5e214558502` · [字段定义](../../DATASET.md)*
