# Gunnarguy/OpenIntelligence

⭐ 39 · Swift · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Gunnarguy/OpenIntelligence) · [官网](https://apps.apple.com/app/apple-store/id6756559175?pt=127101782&ct=GitHub_Repo&mt=8) · 个人维护

**iPhone/iPad/Mac 本地文档问答应用，答案附出处引用**

面向个人文档的端侧 RAG 应用：导入 PDF、扫描件、Office 文件、录音与代码后建立可检索库，回答问题时给出对应原文段落引用，证据不足时声明无法回答。读取、索引、检索、排序与核验均在设备上运行，支持飞行模式；答案由 Apple Foundation Models 端侧模型生成，iOS/iPadOS/macOS 27 上可经用户批准改用 Private Cloud Compute。检索采用 Granite 嵌入与 SQLite FTS5 (BM25) 混合搜索加 Granite 重排器。免费下载含付费计划，MIT 开源，单人开发。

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

- 端侧运行完整 RAG 流水线，支持离线使用，无第三方 AI 服务
- Granite 嵌入 + BM25 混合检索与 Granite 重排，经 Core ML 在设备运行
- 三种回答模式：Standard、Deep Think（最多 8 轮推理）、Maximum（最多 50 轮推理）
- 答案附来源段落、页码与分数，未经核验的答案标注 Unverified

## 适用场景

- 在手机上离线检索和提问自己的医疗、法律、财务类文件
- 对扫描件和 Office 文档提问并要求给出原文出处
- 跨多份文档做多步推理问答（Deep Think/Maximum 模式）

## 场景标签

`文档问答` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L23: Everything that makes it work runs on your iPhone, iPad or Mac: reading the files, indexing them, searching them,
> L51: |**Writes answers with**|Apple's Foundation Models: the on-device model, or Private Cloud Compute when you approve 
> L52: |**Searches with**|IBM's Granite embedding small English R2 for meaning and SQLite FTS5 (BM25) for exact words, the

## 星数曲线

```mermaid
xychart-beta
    title "Gunnarguy/OpenIntelligence 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-31", "2027-01-01"]
    y-axis "stars" 28 --> 40
    line [30, 29, 34, 35, 36, 39, 39]
```

2026-12-02 30 → 2027-01-01 39（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `2cf91afd90f8` · [字段定义](../../DATASET.md)*
