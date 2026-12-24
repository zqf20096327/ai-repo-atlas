# Gunnarguy/OpenIntelligence

⭐ 36 · Swift · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Gunnarguy/OpenIntelligence) · [官网](https://apps.apple.com/app/apple-store/id6756559175?pt=127101782&ct=GitHub_Repo&mt=8) · 个人维护

**iOS/macOS 本地文档问答应用：对自有 PDF 生成带引用的回答**

一款 Apple 原生的 iOS/iPadOS/macOS 应用，面向个人文档问答场景：导入 PDF、Office 文件、扫描件、录音或文本后建立可检索库，回答附来源段落引用，无证据时声明无法回答。检索用 Granite embedding 与 SQLite FTS5 (BM25) 混合再加 Granite reranker，均经 Core ML 在设备上运行；回答由 Apple Foundation Models 的端侧模型生成，Private Cloud Compute 需用户批准且仅限 macOS 27 路径。需能运行 Apple Intelligence 的设备。App Store 分发，MIT 开源，另有付费计划。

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

- 答案附来源段落引用，无证据时声明未支持（Unverified 标签）
- 端侧混合检索：Granite embedding + BM25 + Granite reranker（Core ML）
- 三种回答模式：Standard、Deep Think、Maximum
- README 附逐版本基准测量数据与运行记录

## 适用场景

- 在 iPhone/Mac 上离线查询自己导入的合同、论文、手册
- 对 PDF 中的表格数值做定位提取
- 不希望文档上传第三方服务的本地问答

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L17: OpenIntelligence is a research librarian for the documents you own. You import PDFs, Office files, scans, code,
> L23: Everything that makes it work runs on your iPhone, iPad or Mac: reading the files, indexing them, searching them,
> L51: |**Writes answers with**|Apple's Foundation Models: the on-device model, or Private Cloud Compute when you approve 

## 星数曲线

```mermaid
xychart-beta
    title "Gunnarguy/OpenIntelligence 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-12-04", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-24"]
    y-axis "stars" 28 --> 37
    line [30, 29, 34, 35, 36, 36]
```

2026-11-25 30 → 2026-12-24 36（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c90a29cc417d` · [字段定义](../../DATASET.md)*
