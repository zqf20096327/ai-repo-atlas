# harvardartmuseums/data-grinder

⭐ 17 · Python · 推送 2026-12-20 · [GitHub](https://github.com/harvardartmuseums/data-grinder) · 组织维护

**把图片批量送入多家视觉服务提取标签/人脸/文本/向量**

Harvard Art Museums 提供的 Python 脚本与服务，将图像依次交给第三方计算机视觉服务处理，提取颜色、哈希、人脸、文本、标签、描述与图像嵌入；接入 Clarifai、Imagga、Google Vision、Microsoft Cognitive Services、AWS Rekognition 及多家 Bedrock/Gemini/Mistral 等模型。LLM 调用用 ThreadPoolExecutor 并行派发，嵌入结果以 base64 float32 返回，并按 token 配额做令牌桶限速。需配置各服务的 API key，部分列出的服务已标注弃用日期。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次性接入约 40 个视觉/多模态服务，输出标签、人脸、文本、颜色与描述
- 多个模型并行派发（ThreadPoolExecutor），响应时间约等于最慢模型
- 图像缓存支持本地与 S3 双后端，多尺寸层级避免重复下载
- 图像嵌入以 base64 float32 返回，并按 token/分钟配额自整定限速

## 适用场景

- 为博物馆藏品图像批量生成标签、颜色与描述元数据
- 用图像嵌入向量做相似检索与自然语言图片搜索
- 对比多家视觉服务对同一图像的输出结果

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: A simple script and service for running an image through third party computer vision services that extract faces, te
> L100: HAM Color Service: extract colors
> L178: Embedding models return a vector describing an image rather than text about it, for similarity search and, with a 

## 星数曲线

```mermaid
xychart-beta
    title "harvardartmuseums/data-grinder 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-04 17 → 2027-01-02 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `db6aa0e08046` · [字段定义](../../DATASET.md)*
