# QwenLM/Qwen-Image-Layered

⭐ 2,261 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/QwenLM/Qwen-Image-Layered) · 组织维护 · 中文 README

**将图像分解为多个可独立编辑 RGBA 图层的生成模型**

Qwen-Image-Layered 是一个图像分解模型：输入单张图像，输出多个 RGBA 图层，每个图层可独立调整大小、移动、重着色而不影响其他内容，且支持可变层数与递归分解。提供 diffusers pipeline 推理、Gradio 网页界面（导出 pptx/zip/psd）、以及配合 Qwen-Image-Edit 编辑图层后重新合并的工具脚本。权重针对图生多 RGBA 分解任务微调，文本提示仅用于描述整图内容，文生多 RGBA 能力有限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图像分解为多个 RGBA 图层，各层可独立编辑
- 支持可变层数分解与递归分解
- Gradio 界面导出 pptx/zip/psd 分层文件
- diffusers 提供 QwenImageLayeredPipeline

## 适用场景

- 把图片拆成图层后移动、缩放、删除物体
- 重着色或替换图中某一元素而不影响其余内容
- 导出 PSD/PPTX 分层文件在编辑软件中继续加工

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L4: We are excited to introduce **Qwen-Image-Layered**, a model capable of decomposing an image into multiple RGBA layer
> L32: from diffusers import QwenImageLayeredPipeline

## 星数曲线

```mermaid
xychart-beta
    title "QwenLM/Qwen-Image-Layered 星数(近 22 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 2209 --> 2266
    line [2214, 2213, 2215, 2222, 2224, 2223, 2224, 2230, 2235, 2238, 2239, 2241, 2244, 2246, 2250, 2253, 2257, 2260, 2262, 2260, 2261, 2261]
```

2026-11-30 2,214 → 2026-12-29 2,261（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `be0a078527d3` · [字段定义](../../DATASET.md)*
