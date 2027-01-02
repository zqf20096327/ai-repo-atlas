# hardikjp7/SOPilot

⭐ 4 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/hardikjp7/SOPilot) · 个人维护

**安全运营 RAG 助手：告警转带引用的处置清单与工单**

面向安全运营中心的检索增强助手，将原始告警 JSON 解析为含 IoC 与攻击分类的结构化结果，从本地 playbook 知识库以语义+BM25 混合检索生成带逐步引用的处置清单，再经确定性校验与第二模型复核剔除无依据步骤，最终生成需分析师署名批准的事件工单并记录审计轨迹。无匹配程序时返回显式升级而非编造步骤。技术栈为 FastAPI/React/Chroma/SQLite，依赖外部模型网关提供 Responses、结构化输出与嵌入能力；种子语料仅合成数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个清单步骤引用 playbook ID、步骤 ID 与精确原文，校验器剔除无依据步骤
- 混合语义+BM25 检索，支持 lookup_cve 函数调用查 CVE 记录
- 无匹配或低置信度时返回显式 fallback（no_matching_sop/low_confidence）
- 分析师署名批准、审计轨迹记录各阶段模型/时间戳/哈希

## 适用场景

- 告警响应时快速生成有出处的遏制清单供人工复核
- 将响应流程与事件工单记录整合为可审计的单一流程
- 对无法匹配 playbook 的告警做显式升级而非 improvised 处置

## 场景标签

`RAG` `网络安全` · 领域:知识与检索

## 证据(README 行号)

> L7: SOPilot is a retrieval-augmented assistant for security operations. It turns a raw security alert into a verified co
> L29: |Playbook and CVE retrieval|Searches a local knowledge base using semantic similarity and BM25; looks up CVE record
> L31: |Verification|Checks citations deterministically, then judges support with a separate model pass; drops unsupported

## 星数曲线

```mermaid
xychart-beta
    title "hardikjp7/SOPilot 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-24", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-14 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `b1264bbccaef` · [字段定义](../../DATASET.md)*
