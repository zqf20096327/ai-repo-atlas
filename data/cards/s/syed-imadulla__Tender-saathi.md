# syed-imadulla/Tender-saathi

⭐ 13 · Python · 推送 2026-10-19 · [GitHub](https://github.com/syed-imadulla/Tender-saathi) · [官网](https://tendersaathi.vercel.app) · 个人维护

**面向印度采购团队的招标文件 BIS 标准匹配与证据核验系统**

基于本地 BIS 目录（35,208 条记录）的招标技术规范审计系统：从 PDF/图片/文本中提取技术要求，用 SQLite FTS5 BM25 词法检索与稠密语义嵌入匹配印度标准，交叉引用成文法公报语料给出逐字条款引证，并按证据等级（CLAUSE_VERIFIED/CATALOGUE_DISCOVERED/SAFE_ABSTENTION）标记结果，不确定项转入人工复核队列。100% 离线运行本地 SQLite 索引与本地嵌入，支持导出 Markdown/JSON/CSV 审计报告。技术栈 Python 3.11 + React 18。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 匹配 35,208 条 BIS 目录记录，含标准生命周期状态（active/superseded/withdrawn）核查
- 三级证据分级标签并区分目录元数据与已验证条款文本
- 自动分离商业条款（EMD、保函等）与工程规格，商业条款安全弃答
- 100% 离线运行，依赖本地 SQLite 索引与本地嵌入

## 适用场景

- 上传招标 PDF，自动匹配对应 BIS 标准编号并给出条款证据
- 审查招标文件中被引用的标准是否已作废或被新版取代
- 将混入的商业条款从标准匹配中剔除并标记需澄清的技术参数

## 场景标签

`RAG` `文档解析` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: An open-source, evidence-backed decision-support system for technical tender specification auditing against Bureau o
> L22:  Tender Saathi extracts technical requirements from tender documents, matches them across 35,208 BIS standards usin
> L51: 3. **Catalogue Search**: It queries 23,510 active BIS catalogue records using fast lexical search (SQLite FTS5 BM25

## 星数曲线

```mermaid
xychart-beta
    title "syed-imadulla/Tender-saathi 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-10", "2026-12-19", "2026-12-23"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 13]
```

2026-12-05 11 → 2026-12-23 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `2c7098239112` · [字段定义](../../DATASET.md)*
