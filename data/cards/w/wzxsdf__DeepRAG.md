# wzxsdf/DeepRAG

⭐ 116 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/wzxsdf/DeepRAG) · 个人维护 · 中文 README

**可自托管的 CRAG 知识库问答系统，回答带引用**

基于 LangGraph 的 Corrective RAG 问答系统，将问答实现为检索→证据评估→生成→校验的状态机：证据不足时改写查询重检索，答案缺陷时带反馈重生成，无法证实则明确降级。检索用 BGE-M3 dense + Qdrant BM25 混合召回并经 Cross-Encoder 重排，自带 golden 消融基线、独立异模型 judge、不可答负样本与可断点续跑的评测器。面向单实例自托管部署，提供 Web UI、REST API、MCP Server 与 CLI 四种入口，强制 JWT 鉴权与用户级知识库隔离。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- CRAG 自纠闭环状态机：entry→pre_rewrite→retrieve→grade→generate→verify
- BGE-M3 dense + Qdrant BM25 sparse 混合检索，加权 RRF 融合后 Cross-Encoder 重排
- 可复现评测体系：golden 消融基线、异模型 judge、不可答负样本与断点续跑
- 多种入口：Web UI、REST API、MCP Server（Claude Code/Cursor）、CLI

## 适用场景

- 自建知识库问答，回答可回溯到页码与原文片段
- 调整检索或生成链路后用同一基线衡量效果变化
- 通过 MCP 在 Claude Code/Cursor 中检索知识库
- 用 LongBench 跑批器复现文档问答实验

## 场景标签

`RAG` `文档问答` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L16: DeepRAG 是一个可自托管的 RAG 问答系统。它把问答过程实现为一条 **CRAG（Corrective RAG，纠正式检索增强生成）** 状态机：检索 → 证据评估 → 生成 → 校验；证据不足时改写查询后重检索，答案有缺
> L73: |**CRAG 自纠闭环**|`entry → pre_rewrite → retrieve → grade → generate → verify` 的状态机；证据缺口触发查询改写，答案缺陷触发带反馈重生成，最终来源明确标记为 

## 星数曲线

```mermaid
xychart-beta
    title "wzxsdf/DeepRAG 星数(近 18 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 8 --> 125
    line [17, 29, 32, 38, 42, 44, 57, 100, 102, 105, 106, 108, 109, 110, 113, 115, 116, 116]
```

2026-11-28 17 → 2026-12-26 116（+99）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e77e8303e3f7` · [字段定义](../../DATASET.md)*
