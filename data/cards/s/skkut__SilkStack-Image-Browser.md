# skkut/SilkStack-Image-Browser

⭐ 37 · TypeScript · MPL-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/skkut/SilkStack-Image-Browser) · [官网](https://skkut.github.io/silkstack) · 个人维护

**本地浏览与整理 ComfyUI 生成图像的管理器**

面向本地浏览 AI 生成图像的桌面应用，是 Image MetaHub v0.13.0 的 fork。扫描本地文件夹并解析 ComfyUI、Automatic1111 的元数据，支持按 prompt、模型、steps、CFG、sampler、seed 等字段搜索过滤，提供自适应网格、相册、相似图聚类堆叠、双图对比擦除、拖拽图片到 ComfyUI 载入工作流。AI 功能（语义搜索、自动打标、相似堆叠）为付费部分，通过本地 GPU 上的 WebGPU 运行，不上传数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 解析 ComfyUI 与 Automatic1111 元数据，按模型、CFG、sampler、seed 等过滤
- 基于本地嵌入模型的语义搜索与跨语言查询（Qwen3-Embedding 或 Arctic Embed）
- 本地 LLM 自动生成最多 15 个标签及同义词
- 向量相似度聚类堆叠，附 prompt 差异高亮

## 适用场景

- 本地整理与检索 ComfyUI 生成的图片库
- 按语义描述找回记不清 prompt 的图片
- 挑选同主题生成的相似图做 LoRA 训练集
- 拖拽图片到 ComfyUI 自动载入工作流

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: **SilkStack Image Browser** is a **local image browser and manager** focused on viewing AI-generated images.
> L25: - **AI features (premium)** - semantic search, AI auto-tagging and similarity stacks, all running **fully locally**
> L47: The AI features are the premium part of SilkStack. They are unlocked with a license key in **Settings → License** -

## 星数曲线

```mermaid
xychart-beta
    title "skkut/SilkStack-Image-Browser 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-12-03", "2026-12-18", "2026-12-19"]
    y-axis "stars" 33 --> 38
    line [34, 35, 36, 37, 37]
```

2026-11-20 34 → 2026-12-19 37（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `b4a32509fcae` · [字段定义](../../DATASET.md)*
