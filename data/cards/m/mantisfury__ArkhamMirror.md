# mantisfury/ArkhamMirror

⭐ 517 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/mantisfury/ArkhamMirror) · 个人维护

**为调查记者提供的本地优先文档情报分析平台**

名为 SHATTERED 的模块化本地优先平台，用于文档分析与调查性研究。采用 ArkhamFrame 核心加可插拔 shard 的架构，核心 Frame 提供 17 项服务（数据库、向量存储、LLM 接入、任务队列等），shard 覆盖文档摄取、OCR、实体抽取、语义/关键词混合搜索、ACH 假设分析、可信度评估、模式/异常/矛盾检测、图与时间线可视化及多格式导出。默认 Docker 部署，标准配置阻断对外 provider 连接，支持无 AI/GPU 的降级运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ArkhamFrame 17 项核心服务 + 模块化 shard 插拔架构
- 本地 Tesseract OCR，可选 Vision LLM（本地 Qwen-VL 或云端 API）
- ACH 竞争性假设分析含魔鬼代言人模式与 premortem
- pgvector 语义搜索 + PostgreSQL BM25 混合检索

## 适用场景

- 对大量 PDF/DOCX/图片文档做结构化摄取与实体抽取
- 用 ACH 矩阵组织竞争假设与证据评分
- 构建调查对象的实体关系图谱与时间线
- 离线/隔离环境下处理敏感调查材料

## 场景标签

`知识图谱` `RAG` `语义搜索` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L5: **A modular, local-first platform for document analysis and investigative research**
> L89: SHATTERED uses the **Voltron** architectural philosophy: a modular, plug-and-play system where self-contained shard
> L112: |**AI Junior Analyst**|LLM-powered analysis across all shards - anomaly detection, contradiction finding, pattern 

## 星数曲线

```mermaid
xychart-beta
    title "mantisfury/ArkhamMirror 星数(近 13 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-26", "2026-12-02", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17"]
    y-axis "stars" 504 --> 518
    line [505, 506, 507, 508, 509, 510, 512, 513, 514, 515, 516, 517, 517]
```

2026-11-18 505 → 2026-12-17 517（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `6ef65449d5bc` · [字段定义](../../DATASET.md)*
