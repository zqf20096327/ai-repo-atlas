# skkut/SilkStack-Image-Browser

⭐ 38 · TypeScript · MPL-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/skkut/SilkStack-Image-Browser) · [官网](https://skkut.github.io/silkstack) · 个人维护

**本地浏览管理 ComfyUI/A1111 生成图与视频的工具**

面向本地 AI 生成内容的图片浏览器与库管理工具：扫描文件夹并解析 ComfyUI、Automatic1111 等工具写入的元数据（含 WebP），支持按 prompt、模型、base model、sampler、seed 等过滤搜索，实时监听输出目录，支持拖拽图片到 ComfyUI 还原工作流。部分功能为付费（premium）项，其中 AI 功能（语义搜索、自动打标、相似堆叠、LoRA caption 生成）通过 license key 解锁，全部经 WebGPU 在本地 GPU 运行，无需云端与 API key；嵌入模型可从 Qwen3-Embedding 或 Arctic Embed 中选择。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 解析 ComfyUI/Automatic1111 元数据，按 prompt、模型、seed 等过滤
- 语义搜索与 AI 自动打标经 WebGPU 全本地运行，无需 API key
- 相似堆叠按向量相似度归组变体，并高亮 prompt 差异词
- LoRA caption 生成：本地视觉模型为相册逐图写 .txt 标注导出

## 适用场景

- 整理与检索本地 ComfyUI 生成的图片和视频库
- 为 LoRA 训练从相册导出带 caption 文件的数据集
- 按含义描述（跨语言）查找生成图
- 将生成图拖入 ComfyUI 快速还原 prompt 与工作流

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: **SilkStack Image Browser** is a **local image browser and manager** focused on viewing AI-generated images & videos
> L29: - **AI features (premium)** - semantic search, AI auto-tagging and similarity stacks, all running **fully locally**
> L146: The AI features are the premium part of SilkStack. They are unlocked with a license key in **Settings → License** 

## 星数曲线

```mermaid
xychart-beta
    title "skkut/SilkStack-Image-Browser 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-03", "2026-12-18", "2026-12-21"]
    y-axis "stars" 33 --> 39
    line [34, 35, 36, 37, 38]
```

2026-11-22 34 → 2026-12-21 38（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `2f276db58753` · [字段定义](../../DATASET.md)*
