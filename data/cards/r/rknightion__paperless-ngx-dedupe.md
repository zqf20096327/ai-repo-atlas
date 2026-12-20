# rknightion/paperless-ngx-dedupe

⭐ 30 · TypeScript · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/rknightion/paperless-ngx-dedupe) · [官网](https://m7kni.io/paperless-ngx-dedupe/) · 个人维护

**为 paperless-ngx 查找并清理重复文档的去重工具**

面向 Paperless-NGX 实例的文档去重与 AI 元数据辅助工具：同步文档库后，用 MinHash 签名加局部敏感哈希发现近似重复候选，以加权 Jaccard 相似度评分并对比 OCR 文本供人工逐一或批量裁决；另可通过 OpenAI 模型抽取通讯员、文档类型与标签，附置信度评分与证据片段。以单容器部署，内嵌 SQLite，无外部依赖，提供 Web UI、REST API 与 CSV 报告导出。自身无登录机制，需置于可信网络或认证代理之后。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MinHash/LSH 检测精确哈希无法覆盖的近似重复
- 重复文档并排比对（OCR 文本 diff）支持批量裁决
- LLM 元数据抽取带逐字段置信度与证据片段，引用既有分类避免重复建档
- Docker 单容器部署，内嵌 SQLite，无外部依赖

## 适用场景

- 清理 paperless-ngx 文档库中积累的重复扫描件
- 合并前并排比对近似重复文档的 OCR 内容
- 为入库文档自动补全通讯员、类型与标签并人工审核

## 场景标签

 · 领域:文档管理/工具

## 证据(README 行号)

> L5: A document deduplication and AI-powered metadata companion for Paperless-NGX. It syncs your documents, identifies du
> L17: - **Automatic classification** -- extract correspondents, document types, and tags from document text using OpenAI 
> L30: - **Single container deployment** -- Docker with embedded SQLite, no external dependencies

## 星数曲线

```mermaid
xychart-beta
    title "rknightion/paperless-ngx-dedupe 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-12-05", "2026-12-13", "2026-12-20"]
    y-axis "stars" 27 --> 31
    line [28, 29, 30, 30]
```

2026-11-21 28 → 2026-12-20 30（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `cb974381218e` · [字段定义](../../DATASET.md)*
