# skkut/SilkStack-Image-Browser

⭐ 39 · TypeScript · MPL-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/skkut/SilkStack-Image-Browser) · [官网](https://skkut.github.io/silkstack) · 个人维护

**本地浏览管理 ComfyUI 生成图片视频的工具，含本地 AI 检索**

面向本地机器的 AI 生成图片/视频浏览器与管理器：扫描文件夹并解析 ComfyUI、Automatic1111 等工具的元数据，支持按提示词、模型、采样器、seed 等过滤检索，网格自适应宽高比，实时监控输出目录，可拖拽图片回 ComfyUI 载入工作流。AI 部分属于付费（premium）功能：基于本地嵌入模型的语义搜索、本地 LLM 自动打标、相似图堆叠与 LoRA 描述词生成，全部经 WebGPU 在本地运行，通过 Gumroad 购买许可证密钥解锁，提供 7 天试用或一次性终身许可。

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

- 解析 ComfyUI/Automatic1111 元数据，按提示词、模型、CFG、seed 等过滤
- 本地语义搜索与 AI 自动打标，经 WebGPU 全本地运行，无 API key
- 相似图堆叠与提示词差异高亮，按 Prompt/Model/LoRA 分组
- LoRA 描述词生成：本地视觉模型为相册每张图生成可编辑 caption 并导出 .txt

## 适用场景

- 整理和检索 ComfyUI 输出的图片与视频库
- 按语义描述找图，或按基础模型（SDXL、Flux 等）筛选浏览
- 把相册导出为 LoRA 训练数据集（图片配 caption 文件）

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: **SilkStack Image Browser** is a **local image browser and manager** focused on viewing AI-generated images & videos
> L29: - **AI features (premium)** - semantic search, AI auto-tagging and similarity stacks, all running **fully locally**
> L146: The AI features are the premium part of SilkStack. They are unlocked with a license key in **Settings → License** 

## 星数曲线

```mermaid
xychart-beta
    title "skkut/SilkStack-Image-Browser 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 34 --> 40
    line [35, 36, 37, 38, 39, 39]
```

2026-11-25 35 → 2026-12-24 39（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `6517317f0f41` · [字段定义](../../DATASET.md)*
