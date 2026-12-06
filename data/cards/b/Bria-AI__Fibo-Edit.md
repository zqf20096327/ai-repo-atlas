# Bria-AI/Fibo-Edit

⭐ 54 · Python · 推送 2026-11-03 · [GitHub](https://github.com/Bria-AI/Fibo-Edit) · [官网](https://bria.ai) · 组织维护

**面向专业用户的结构化 JSON 控制图像编辑模型**

Bria AI 开发的 8B 参数图像编辑模型，基于 VGL 范式以结构化 JSON 描述光照、构图、风格等编辑参数，配合源图与可选 mask 生成编辑结果。提供 base 与蒸馏至 4 步的 turbo 两个 checkpoint，支持多参考图编辑、LoRA 微调与自定义领域模型。以开源权重（非商业许可）+ ComfyUI 节点 + API 端点三种形式提供，结构化提示生成支持 Gemini API 或本地 VLM 两种模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 结构化 JSON 输入控制编辑参数（光照/构图/风格/相机）
- 原生 mask 编辑与多参考图编辑（多参考需 API 模式）
- 支持 LoRA 微调以适配特定编辑领域
- 训练数据全部为已授权数据（面向商业合规）

## 适用场景

- 按明确参数对产品图进行改色、重打光、换风格等编辑
- 用 mask 精确只改图片指定区域
- 用成对图片数据集微调出领域专用编辑模型

## 场景标签

`图像生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L46:  Most image editing models rely on loose, ambiguous text prompts, but not FIBO-Edit. FIBO-Edit introduces a new par
> L53:  FIBO-Edit is natively built on Visual GenAI Language (VGL). VGL standardizes image generation by replacing vague n
> L121: from diffusers import BriaFiboEditPipeline

## 星数曲线

```mermaid
xychart-beta
    title "Bria-AI/Fibo-Edit 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-11", "2026-12-06"]
    y-axis "stars" 51 --> 55
    line [52, 53, 54, 54]
```

2026-11-06 52 → 2026-12-06 54（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `442b49a71706` · [字段定义](../../DATASET.md)*
