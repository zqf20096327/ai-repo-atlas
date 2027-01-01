# rknightion/paperless-ngx-dedupe

⭐ 33 · TypeScript · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/rknightion/paperless-ngx-dedupe) · [官网](https://m7kni.io/paperless-ngx-dedupe/) · 个人维护

**为 Paperless-NGX 查找并清理近似重复文档的工具**

自托管的 Paperless-NGX（v2/v3）重复文档检测工具：将文档库同步到本地 SQLite，用 MinHash 与 LSH 索引在 O(n log n) 时间内找候选对，结合加权 Jaccard 与模板惩罚评分区分共享样板文字的文件，在 Web UI 和 REST API 中并排展示 OCR 文本差异供人工确认，不在上游自动删除。可选启用 AI 元数据建议（标题/通信人/标签等），经逐字段置信度审核后应用。单容器部署，内嵌 SQLite，无 Redis 或外部数据库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MinHash/LSH 索引的近似重复检测，捕捉精确哈希遗漏的重扫文档
- 样板感知评分：模板惩罚区分共享信头与真实重复
- 审核优先工作流：并排 OCR diff、相似度图、批量操作与回收站撤销
- 可选 AI 元数据建议，支持 OpenAI 兼容本地服务器

## 适用场景

- 清理文档管理系统中重扫描产生的近似重复文件
- 识别反复出现的模板化账单/发票中的真实重复
- 为 Paperless-NGX 文档批量补充标题、标签等元数据

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L10: Paperless NGX Dedupe is a self-hosted duplicate finder and optional AI metadata companion for Paperless-NGX (v2 and
> L68: - **Structured classification** - suggests titles, correspondents, document types, tags, and existing Paperless cus

## 星数曲线

```mermaid
xychart-beta
    title "rknightion/paperless-ngx-dedupe 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-13", "2026-12-31", "2027-01-01"]
    y-axis "stars" 27 --> 34
    line [28, 29, 30, 31, 33]
```

2026-12-03 28 → 2027-01-01 33（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `2d88373310bd` · [字段定义](../../DATASET.md)*
