# SAP/custom-agentic-cookbook

⭐ 10 · Python · Apache-2.0 · 推送 2026-11-18 · [GitHub](https://github.com/SAP/custom-agentic-cookbook) · 组织维护

**为开发者在 SAP BTP 上构建自定义 AI Agent 的菜谱集**

SAP 维护的 Cookbook，提供菜谱、可运行样例与 Agent Skills，用于在 SAP BTP 上构建自定义 AI Agent，覆盖主权与受监管区域部署。核心路径为本地运行 mock 生产订单 Agent、部署到 Kyma、通过 Customer-Managed Joule 的 BYOA 接入 Joule；附 cookbookctl 清单校验工具与 9 个技能（AI Core、HANA 向量检索、知识图谱等）。仓库处于活跃开发状态，各菜谱需自行核对前置条件与验证状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 三步核心路径：本地 mock Agent → Kyma 部署 → 经 CMJ 接入 Joule（BYOA）
- 9 个 Agent Skills（Agent Skills 格式，npx skills add 安装）
- cookbookctl 工具校验并渲染免凭据 pilot 清单，仅做只读账户发现
- 10 个可选菜谱覆盖区域可用性、模型网关、HANA 向量检索、GitOps、遥测评估

## 适用场景

- 在主权或受监管区域（中国、NS2、KSA）部署自定义 AI Agent
- 将代码 Agent 通过 BYOA 接入 Customer-Managed Joule
- 在 SAP HANA 上构建文档检索增强生成或知识图谱查询

## 场景标签

`模型网关` `知识图谱` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L5: Recipes, runnable samples, and agent skills for building custom AI agents on
> L6: SAP Business Technology Platform (SAP BTP), including sovereign and regulated
> L111: |Bring your own model|Serve a custom model through SAP AI Core|

## 星数曲线

```mermaid
xychart-beta
    title "SAP/custom-agentic-cookbook 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-17"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-16 10 → 2026-12-17 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `88c1e6eabd08` · [字段定义](../../DATASET.md)*
