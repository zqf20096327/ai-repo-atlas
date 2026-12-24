# NidAll/comfyui-ming-image-prompt-builder

⭐ 19 · Python · GPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/NidAll/comfyui-ming-image-prompt-builder) · 个人维护

**ComfyUI 中为 Ming-Image 文生图构建结构化 JSON 提示词的可视化节点**

面向 ComfyUI 的自定义节点包，含两个共享画布的可视化结构化提示词编辑器：Ming Image Prompt Builder 生成 Ming-Image-0.1-Design 的 JSON 提示词，MOSS Image Layout Prompt Builder 生成 MOSS-Image Layout 提示词。用户在画布上绘制矩形区域、填写对象描述与精确文字，导出符合固定 schema 的 JSON，经 CLIP Text Encode 接入文生图工作流。安装仅放置于 custom_nodes 目录并重启，Python 侧复用 ComfyUI 既有依赖，包内不含模型下载与推理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 画布拖拽绘制语义区域，导出符合固定 schema 的 Ming JSON 提示词
- Exact Text 字段逐字保留大小写、标点、Unicode 与换行
- JSON 导入带先验证后生效的执行优先级与告警机制
- 提供示例工作流、单元测试与 Playwright 浏览器测试

## 适用场景

- 在 ComfyUI 中为 Ming-Image-0.1-Design 编排多区域构图提示词
- 需要精确控制生成图像内嵌文字内容的场景
- 复用或交换结构化提示词 JSON 工作流

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L3: Two visual structured-prompt editors for ComfyUI that share one canvas: **Ming Image Prompt Builder** for Ming-Image
> L11: Place this repository at `ComfyUI/custom_nodes/ComfyUI-Ming-Image-Prompt-Builder/`, restart ComfyUI, and refresh th

## 星数曲线

```mermaid
xychart-beta
    title "NidAll/comfyui-ming-image-prompt-builder 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-05", "2026-12-24"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-25 18 → 2026-12-24 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `3268e6f81ff7` · [字段定义](../../DATASET.md)*
