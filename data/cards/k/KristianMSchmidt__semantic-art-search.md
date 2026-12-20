# KristianMSchmidt/semantic-art-search

⭐ 23 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/KristianMSchmidt/semantic-art-search) · [官网](https://semantic-art-search.com/) · 个人维护

**跨七个博物馆馆藏的语义/图像向量搜索站点**

面向用户的艺术品语义搜索站点：以文本描述或上传图片检索七个博物馆的开放馆藏数据。用 Jina CLIP v2 将图像与文本嵌入到共享 256 维向量空间，由 Qdrant 做相似度排序，提供视觉搜索、标题搜索、相似作品、图片上传搜索及基于 UMAP 投影的可视化艺术地图，并可按博物馆、作品类型、年代过滤。后端为 Django 5.1，数据通过 ETL 管道从各博物馆 API 抓取、转换并生成嵌入；代码 MIT 许可，仅收录公有领域/开放访问作品。本地运行需 Docker 及 Jina/OpenAI API 账号与 S3 存储桶。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文本与图片统一嵌入（Jina CLIP v2，256 维向量空间）
- 四种检索模式：视觉搜索、标题搜索、相似作品、图片上传搜索
- 预计算 UMAP 投影的艺术地图，deck.gl 绘制
- 无需密钥的公开 REST API（带速率限制）

## 适用场景

- 用自然语言描述画面内容来查找艺术品
- 上传一张图片找视觉上相似的馆藏作品
- 在艺术地图上按视觉相似度浏览作品分布
- 通过 REST API 以编程方式检索博物馆数据

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L9: Jina CLIP v2 embeds images and text into a shared 256-dimensional vector space, and Qdrant ranks artworks by vector 
> L11: - **Visual Search** (the default) compares the query with image vectors, so it can find a cat in a painting whose r
> L3: Semantic Art Search lets you search open museum collections by describing what you're looking for, or by uploading a

## 星数曲线

```mermaid
xychart-beta
    title "KristianMSchmidt/semantic-art-search 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-21 23 → 2026-12-20 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ce0a4659db3b` · [字段定义](../../DATASET.md)*
