# superdoc/docx-corpus

⭐ 73 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/superdoc/docx-corpus) · [官网](https://docxcorp.us) · 组织维护

**给开发者的 110 万+公开分类 docx 语料数据集**

由 SuperDoc 发布的开放语料：110 万+来自公共网页的真实 Word 文档，已分类。通过带密钥的 API 获取 manifest 后用 curl/wget 下载，元数据、API 与 Hugging Face 数据集开放；无密钥时下载限每天 100 次请求，免费密钥 30 天内可取 10 万文件。流水线源码以 MIT 许可开放，需 Bun 运行校验，另有下架请求机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1.1M+ 来自公共网页的真实 docx 文档，已分类
- 通过 API manifest + curl/wget 下载，Hugging Face 数据集开放
- 数据许可 ODC-BY 1.0，流水线源码 MIT
- 提供文档下架（takedown）机制

## 适用场景

- 为文档处理工具的输出质量做基准评测
- 为 NLP/机器学习训练获取真实 Word 文档数据
- 构建基于公开文档的研究或数据处理流水线

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5:  1.1M+ real Word documents from the public web, classified and open.
> L17: curl -H "Authorization: Bearer $DOCXCORPUS_KEY" "https://api.docxcorp.us/manifest?type=legal&lang=en" -o manifest.t

## 星数曲线

```mermaid
xychart-beta
    title "superdoc/docx-corpus 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-12-02", "2026-12-04", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-23"]
    y-axis "stars" 70 --> 74
    line [71, 72, 73, 71, 72, 73, 73]
```

2026-11-24 71 → 2026-12-23 73（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `eac0e399ad6a` · [字段定义](../../DATASET.md)*
