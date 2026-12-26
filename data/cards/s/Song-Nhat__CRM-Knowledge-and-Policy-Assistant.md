# Song-Nhat/CRM-Knowledge-and-Policy-Assistant

⭐ 10 · Python · 推送 2026-12-24 · [GitHub](https://github.com/Song-Nhat/CRM-Knowledge-and-Policy-Assistant) · 组织维护

**面向企业内部员工的 CRM 知识与政策检索问答系统**

为授权员工提供的内部 CRM 知识与政策助手：支持越南语流程检索并附条款原文引用，校验权限范围、生效日期与版本状态，输出结构化关键数据字段（Critical Fields），在数据缺失或冲突时保留回答或转交政策负责人（Owner Referral）。采用 5 层架构：Nginx 网关、Next.js 15 前端、FastAPI 模块化单体（含确定性策略门与 Constrained RAG）、Celery 异步任务、PostgreSQL 16 + pgvector 与 Redis 7。RAG 使用离线 ONNX bi-encoder，零外呼；权限与生效性控制在 LLM 提示之外的确定性代码中，fail-closed。范围限于 RFP 的 Base Scope M，不导入客户档案。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性策略门：RBAC、UTC+7 生效日期、5 层权限矩阵、6D scope，fail-closed
- 离线 ONNX bi-encoder + BM25+ + char-4gram TF-IDF 的 Constrained RAG，限制每包 ≤2 次 LLM 调用
- Zero-egress 离线推理，0% 客户 PII
- 7+2 状态政策生命周期与快照时效检查（Celery Beat 调度）

## 适用场景

- 员工用越南语检索内部流程与政策并获得条款引用
- 按权限范围与生效日期控制政策内容的可见与回答
- 政策内容缺失或冲突时转交政策负责人处理

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L13: Trợ lý tri thức và chính sách CRM nội bộ cho nhân viên được ủy quyền — hỗ trợ tra cứu quy trình bằng tiếng Việt có 
> L23: 3. **Application & Deterministic Policy Gate:** `FastAPI` Modular Monolith (`:8000 /api/v1/*`, tổ chức theo **6 Bou

## 星数曲线

```mermaid
xychart-beta
    title "Song-Nhat/CRM-Knowledge-and-Policy-Assistant 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-25 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `96ccaf676513` · [字段定义](../../DATASET.md)*
