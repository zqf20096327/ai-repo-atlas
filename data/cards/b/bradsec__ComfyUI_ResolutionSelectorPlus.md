# bradsec/ComfyUI_ResolutionSelectorPlus

⭐ 24 · Python · MIT · 推送 2026-11-08 · [GitHub](https://github.com/bradsec/ComfyUI_ResolutionSelectorPlus) · 个人维护

**给 ComfyUI 用户提供分辨率与空 latent 选择的自定义节点**

ComfyUI 自定义节点，用于图像生成工作流中快速选择分辨率并生成空 latent：支持按命名长宽比与百万像素筛选分辨率，最多四个分辨率槽位，每槽输出宽、高、latent 三项；可读取已安装 ComfyUI 的图像模型列表以设定 latent 通道与像素取整倍数，共享 batch_size 输入控制批量。安装方式为 ComfyUI Manager 搜索安装或手动放入 custom_nodes 目录；Auto Set nodes 功能需另装 ComfyUI-KJNodes。旧版节点保留以兼容已保存工作流。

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

- 最多四个分辨率槽位，各槽独立输出宽/高/空 latent
- 按长宽比（17 种命名比例）与百万像素（0.25–4.0）筛选分辨率
- 从已安装 ComfyUI 读取图像模型列表，按模型设定 latent 通道与取整倍数
- 可选 KJNodes 联动自动创建 Set 节点，避免跨工作流长连线

## 适用场景

- 在 ComfyUI 中为文生图工作流快速选好分辨率和 latent
- 一个节点同时给多个 KSampler 提供不同分辨率的 latent
- 管理已保存工作流中旧模型预设的兼容与迁移

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: Custom node for ComfyUI providing easy resolution and empty latent selection for image generation workflows.
> L9: - **Resolution Selector Plus:** pick a named aspect ratio and megapixels, then choose from matching resolutions.
> L52: The dropdown reads `comfy.supported_models.models` at startup. A bundled ComfyUI v0.44.0 snapshot supplies choices 

## 星数曲线

```mermaid
xychart-beta
    title "bradsec/ComfyUI_ResolutionSelectorPlus 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-11-23 24 → 2026-12-22 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ee91fa7de99e` · [字段定义](../../DATASET.md)*
