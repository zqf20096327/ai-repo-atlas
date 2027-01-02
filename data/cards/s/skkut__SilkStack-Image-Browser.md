# skkut/SilkStack-Image-Browser

⭐ 39 · TypeScript · MPL-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/skkut/SilkStack-Image-Browser) · [官网](https://skkut.github.io/silkstack) · 个人维护

**本地管理浏览 ComfyUI 生成图片视频的桌面工具**

本地运行的 AI 生成图片/视频浏览管理器：扫描文件夹并解析 ComfyUI、Automatic1111 等工具写入的元数据，支持按提示词、模型、采样器、种子等过滤搜索，输出文件夹实时监听新增图片，可拖拽图片回 ComfyUI 载入工作流。AI 功能（语义搜索、自动打标、相似堆叠、LoRA caption 生成）经 WebGPU 完全本地运行，属付费高级功能，以订阅或买断许可解锁。安装细节 README 未展示。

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

- 解析 ComfyUI/Automatic1111 元数据，按提示词/模型/采样器等过滤
- 语义搜索与自动打标经 WebGPU 本地运行，无需云服务或 API key
- 相似图按向量相似度折叠为堆叠卡片，支持提示词差异高亮
- LoRA caption 生成器用本地视觉模型产出配对的 .txt 标注文件

## 适用场景

- 整理和检索本地 AI 生图库，按基础模型/提示词筛选
- 语义搜索按含义找图，支持中日语查询匹配英文提示词
- 为 LoRA 训练批量生成图片标注导出数据集
- 对比两版渲染差异，检查提示词改动带来的变化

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
    x-axis ["2026-12-03", "2026-12-18", "2026-12-21", "2026-12-22", "2027-01-02"]
    y-axis "stars" 35 --> 40
    line [36, 37, 38, 39, 39]
```

2026-12-03 36 → 2027-01-02 39（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `dbc4b76272ac` · [字段定义](../../DATASET.md)*
