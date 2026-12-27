# wzxsdf/DeepRAG

⭐ 116 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/wzxsdf/DeepRAG) · 个人维护 · 中文 README

**可自托管的 CRAG 知识库问答系统，回答带引用且可复现评测**

基于 LangGraph 1.x 将问答实现为 CRAG 状态机：检索→证据评估→生成→校验，证据不足触发查询改写重检索，答案缺陷触发带反馈重生成，重试耗尽则降级并标注来源。检索采用 BGE-M3 dense + BM25 sparse 经 RRF 融合后 Cross-Encoder 重排；评测作为一等公民，自带 golden 消融基线、异模型 judge、不可答负样本与断点续跑评测器。面向单实例自托管部署，当前为单默认租户，1.0 验收主路径为 PDF、本地磁盘对象存储与独立入库 worker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CRAG 自纠闭环：entry→pre_rewrite→retrieve→grade→generate→verify 状态机
- BGE-M3 dense + Qdrant BM25 sparse 加权 RRF 融合 + Cross-Encoder 重排
- 可复现评测：golden 消融基线、独立异模型 judge、不可答负样本、断点续跑
- 多种入口：Web UI、REST API、MCP Server（Claude Code/Cursor）、CLI

## 适用场景

- 自托管搭建带引用与来源标记的知识库问答
- 对检索/生成链路改动做消融评测与回退决策
- 把知识库检索接入 Claude Code/Cursor 作为 MCP 工具

## 场景标签

`RAG` `文档问答` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L16: DeepRAG 是一个可自托管的 RAG 问答系统。它把问答过程实现为一条 **CRAG（Corrective RAG，纠正式检索增强生成）** 状态机：检索 → 证据评估 → 生成 → 校验；证据不足时改写查询后重检索，答案有缺
> L74: |**混合检索与精排**|BGE-M3 dense + Qdrant 原生 BM25 sparse，经加权 RRF 融合后用 Cross-Encoder 重排；带端点退化自愈重试、坏窗口熔断和可标定的拒答阈值。|
> L78: |**多种入口**|Web UI（节点进度 + token 流式）、REST API、MCP Server（Claude Code / Cursor）、`deeprag` CLI。|

## 星数曲线

```mermaid
xychart-beta
    title "wzxsdf/DeepRAG 星数(近 18 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27"]
    y-axis "stars" 8 --> 125
    line [17, 29, 32, 38, 42, 44, 57, 100, 102, 105, 106, 108, 109, 110, 113, 115, 116, 116]
```

2026-11-28 17 → 2026-12-27 116（+99）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `53704255cd74` · [字段定义](../../DATASET.md)*
