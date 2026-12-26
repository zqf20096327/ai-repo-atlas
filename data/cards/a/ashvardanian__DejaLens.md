# ashvardanian/DejaLens

⭐ 163 · Swift · 推送 2026-12-25 · [GitHub](https://github.com/ashvardanian/DejaLens) · [官网](https://github.com/unum-cloud/uform) · 个人维护

**iOS 端实时设备上多模态语义搜索演示应用**

基于 Unum Swift 库的演示应用，展示在 Apple 设备上构建实时原生 AI 应用：用 UForm 对摄像头画面与多语言文本进行多模态嵌入，用 USearch 在语义向量空间中做实时搜索，支持文本搜图与图搜图，另可按图片坐标做地理空间搜索，并声称可扩展至 1 亿级条目。通过 git clone 仓库后在 Xcode 中编译运行。面向希望在 Apple 设备上构建设备端 AI 应用的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- UForm 多模态嵌入 + USearch 向量搜索的实时组合
- 支持文本搜图与图搜图两种模式
- 同一引擎支持基于坐标的地理空间搜索
- 设备端处理摄像头实时画面

## 适用场景

- 在 iPhone 上用文字实时搜索相机画面中的内容
- 用一张图检索相似图片
- 按拍摄位置检索图片

## 场景标签

`语义搜索` `多模态` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L5: This Swift demo app shows you how to build real-time native AI-powered apps for Apple devices using Unum's Swift lib
> L6: Under the hood, it uses UForm to understand and "embed" multimodal data, like multilingual texts and images, process
> L7: Once the vector embeddings are computed, it uses USearch to provide a real-time search over the semantic space.

## 星数曲线

```mermaid
xychart-beta
    title "ashvardanian/DejaLens 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 162 --> 164
    line [163, 163]
```

2026-12-25 163 → 2026-12-26 163（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2c83144ca80c` · [字段定义](../../DATASET.md)*
