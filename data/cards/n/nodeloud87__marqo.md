# nodeloud87/marqo

⭐ 582 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/nodeloud87/marqo) · [官网](https://nodeloud87.github.io/marqo/) · 组织维护

**为文本与图像搜索场景提供向量与混合检索的 tensor 搜索引擎**

面向在文本和图像上构建搜索的机器学习工程师：通过 create_index 定义 tensor_fields，用 OpenCLIP 等模型生成嵌入，支持关键词与向量混合检索（alpha 调节权重）、图片-文本联合索引，可本地部署或推送至 Marqo Cloud。README 以计算机视觉工程师视角展示日常工作流程，并提示本地运行适合排查、线上流量需另行考量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索：关键词过滤与嵌入重排序结合
- 支持图片 URL 与文本字段的联合索引
- TENSOR / LEXICAL / HYBRID 三种检索方式
- 本地与 Marqo Cloud 双部署方式

## 适用场景

- 电商商品目录：用户用照片或句子搜商品
- 为产品图文数据构建向量搜索引擎
- 按类别调节关键词与语义检索的权重配比

## 场景标签

`语义搜索` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L5:  Marqo - tensor search, vector retrieval, hybrid search, image text indexing
> L26: Most mornings start with a `marqo.Client` session pointed at an index that holds product text and thumbnails togeth
> L32: `create_index` is the first real decision, mainly the `tensor_fields` mapping. The engineer sets `modelProperties` 

## 星数曲线

```mermaid
xychart-beta
    title "nodeloud87/marqo 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 635
    line [44, 174, 251, 367, 433, 500, 567, 582, 582]
```

2026-12-24 44 → 2027-01-02 582（+538）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `eb797781b76e` · [字段定义](../../DATASET.md)*
