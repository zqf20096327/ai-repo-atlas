# skkut/SilkStack-Image-Browser

⭐ 37 · TypeScript · MPL-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/skkut/SilkStack-Image-Browser) · [官网](https://skkut.github.io/silkstack) · 个人维护

**本地管理浏览 ComfyUI 生成图片视频的工具，含本地 AI 语义搜索**

面向 AI 生成内容的本地图片浏览器与管理器：扫描文件夹并解析 ComfyUI、Automatic1111 等工具的元数据，支持按 prompt、模型、采样器、seed 等过滤检索，实时监视输出目录，可将图片拖入 ComfyUI 还原工作流。AI 功能为付费（premium）部分：本地 WebGPU 运行的语义搜索、自动打标、相似度堆叠与 LoRA 图注生成，需许可证密钥解锁（7 天试用/订阅/终身买断，经 Gumroad 销售）。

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

- 解析 ComfyUI/Automatic1111 元数据，按 prompt、模型、CFG、seed 等过滤
- 本地语义搜索：可选 Qwen3-Embedding 0.6B/4B/8B 或 Arctic Embed 嵌入模型
- 本地视觉模型为相册批量生成 LoRA 训练图注并导出 .txt 文件
- 相似度堆叠按向量相似度分组近重复生成图，支持提示词差异高亮

## 适用场景

- 整理和检索大量 ComfyUI 生成图片，按基础模型筛选浏览
- 为 LoRA 训练从相册导出带图注的数据集
- 用语义搜索按含义描述找图，支持中日文查询匹配英文 prompt
- 本地离线管理图片库，不上传云端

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
    x-axis ["2026-11-20", "2026-11-23", "2026-12-03", "2026-12-18", "2026-12-19"]
    y-axis "stars" 33 --> 38
    line [34, 35, 36, 37, 37]
```

2026-11-20 34 → 2026-12-19 37（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2cc61b487e04` · [字段定义](../../DATASET.md)*
