# utkarsh623/AI-Powered-Assistant-for-On-Premises-and-Cloud-Infrastructure

⭐ 3 · Dart · 推送 2026-12-24 · [GitHub](https://github.com/utkarsh623/AI-Powered-Assistant-for-On-Premises-and-Cloud-Infrastructure) · 个人维护

**为 IT 管理员解答云/本地基础设施安装与排障问题的 RAG 助手**

InfraAssist 是一个检索增强生成问答系统，面向 IT 管理员、云运维、应用支持工程师和新用户，解答 Windows Server、Azure、Citrix、网络与虚拟化的安装与排障问题。答案严格锚定 PostgreSQL/pgvector 索引的审批文档，混合检索（向量+全文+三元组经 RRF 融合）保留错误码与 Event ID，流式输出 8 段式 Markdown 并带可核验的 [S#] 引用；证据低于阈值时拒绝回答，仅提供建议、不执行任何基础设施命令。为 IIT Patna M.Tech 学位论文项目，需自备 Supabase 与 Gemini API key 部署。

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

- 混合检索：768 维向量（HNSW）+ PostgreSQL 全文 + pg_trgm 经 RRF 融合
- 流式答案带 [S#] 引用核验，流后剔除幻觉引用与编造 URL
- 本地脱敏密码/密钥/IP/主机名的日志排障与审批流程
- 30 道留存测试题的可复现评估（Hit@k、MRR、拒答准确率等）

## 适用场景

- 用自然语言查询 Windows Server/Azure/Citrix 的安装与排障步骤
- 管理员维护并审批知识库来源文档
- 上传运维日志做脱敏后审核再排障
- 按论文评估协议测 Hit@k、MRR 与拒答准确率

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L12: InfraAssist helps IT administrators, cloud operators, application support engineers, and new technical users answer
> L37: 1. **Hybrid Retrieval (`hybrid_search` + RRF):** Preserves error codes (`0x80090322`, `0xA8B`), Event IDs (`1014`, 
> L5: > **Academic Context:** M.Tech. (Artificial Intelligence and Data Science) Thesis Project, IIT Patna

## 星数曲线

```mermaid
xychart-beta
    title "utkarsh623/AI-Powered-Assistant-for-On-Premises-and-Cloud-Infrastructure 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `9dd5325aabf1` · [字段定义](../../DATASET.md)*
