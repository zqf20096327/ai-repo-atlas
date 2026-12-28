# bradsec/ComfyUI_ResolutionSelectorPlus

⭐ 24 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/bradsec/ComfyUI_ResolutionSelectorPlus) · 个人维护

**ComfyUI 自定义节点：按比例与百万像素快速选择生图分辨率**

为 ComfyUI 图像生成工作流提供分辨率与空 latent 选择的自定义节点。用户按命名宽高比和百万像素筛选候选分辨率，最多四个槽位各自输出 width/height/latent，共享 batch_size 输入（1–64）。启动时读取 comfy.supported_models 自动发现已安装图像模型，并内置模型快照兜底；可选配合 ComfyUI-KJNodes 自动创建 Set/Get 节点简化连线。另保留 Legacy 节点兼容旧工作流，通过 ComfyUI Manager 或手动 git clone 安装。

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

- 最多四个分辨率槽位，各输出 width/height/empty latent 三元组
- 启动时从 comfy.supported_models 发现图像模型，附内置快照兜底
- 可选 KJNodes 自动创建 Set 节点，Get 节点免长连线
- 分辨率目标按 64/32/16/8 像素逐级对齐到宽高比标签

## 适用场景

- 在 ComfyUI 工作流中按宽高比和目标百万像素快速设定生图分辨率
- 一次生成多个分辨率槽位的空 latent 供 KSampler 使用
- 用 Set/Get 节点减少大型工作流中的跨区长连线

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: Custom node for ComfyUI providing easy resolution and empty latent selection for image generation workflows.
> L9: - **Resolution Selector Plus:** pick a named aspect ratio and megapixels, then choose from matching resolutions.
> L52: The dropdown reads `comfy.supported_models.models` at startup. A bundled model snapshot supplies choices when Comfy

## 星数曲线

```mermaid
xychart-beta
    title "bradsec/ComfyUI_ResolutionSelectorPlus 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-29 24 → 2026-12-28 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `29120dd9ba25` · [字段定义](../../DATASET.md)*
