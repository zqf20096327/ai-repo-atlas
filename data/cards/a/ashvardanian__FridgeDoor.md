# ashvardanian/FridgeDoor

⭐ 58 · Rust · 推送 2026-12-25 · [GitHub](https://github.com/ashvardanian/FridgeDoor) · [官网](https://usearch-images.com) · 组织维护

**面向开发者的图文多模态语义检索演示应用**

基于 UForm、USearch 与 UCall 构建的文本到图像、图像到图像语义检索演示，前端用 Streamlit 实现，检索对象为带预生成嵌入与索引的图像数据集（默认 Unsplash 25k）。GUI 与检索服务可部署在同一或不同服务器。数据集可替换，官方 HuggingFace 页面提供多套已嵌入并建好索引的数据集，格式统一包含图片 URL 列表、UForm 嵌入矩阵与 USearch kANN 索引文件。安装需下载数据文件、pip 安装依赖后运行 Streamlit。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持文本到图像与图像到图像检索
- 附带预构建索引的大规模数据集
- GUI 与检索后端可同机或分离部署
- 多语言多模态 UForm 嵌入

## 适用场景

- 在图像数据集上做语义搜索演示
- 扩展到自己的图像库并生成嵌入索引
- 演示多模态嵌入与向量检索流程

## 场景标签

`语义搜索` `多模态` · 领域:知识与检索

## 证据(README 行号)

> L5: ## Semantic Search Demo with [UForm][uform], [USearch][usearch], and [UCall][ucall]
> L9: - [x] Supports text-to-image and image-to-image search

## 星数曲线

```mermaid
xychart-beta
    title "ashvardanian/FridgeDoor 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 57 --> 59
    line [58, 58]
```

2026-12-25 58 → 2026-12-26 58（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `cd4346324a66` · [字段定义](../../DATASET.md)*
