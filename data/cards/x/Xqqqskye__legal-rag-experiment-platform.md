# Xqqqskye/legal-rag-experiment-platform

⭐ 78 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Xqqqskye/legal-rag-experiment-platform) · 个人维护 · 中文 README

**法律多轮咨询 Agent 平台：图谱驱动追问补全案件要件**

面向刑事法律咨询场景的系统：以四层法律知识图谱（主题社区→类案→法条→构成要件）驱动多轮主动追问，收敛缺失要件并锁定候选罪名；检索侧提供总则/分则双通道意图门控路由与检索前日期多版本硬过滤；另含独立 Agent Runtime（KV-Cache 稳定前缀、HITL 审批、SQLite 续跑、MCP 2.0 工具服务、Python 沙箱、并行 Subagent）与企业多模态 RBAC 知识库。README 附多组消融评测数据与可复现脚本，并声明不构成正式法律意见。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四层法律知识图谱驱动的主动追问与竞争罪名卡片渲染
- 检索前按 [valid_from, valid_to) 区间做日期多版本硬过滤
- 独立 Agent Runtime：KV-Cache 稳定前缀、HITL Diff 审批、34 工具 MCP 2.0 服务
- 四个 Web 工作台：办案对话/企业知识库/图谱可视化/评测实验室

## 适用场景

- 刑事咨询场景中通过多轮追问补全当事人隐瞒的关键事实
- 法律检索时按案发日期过滤已失效的历史法条版本
- 搭建带密级与租户隔离的企业私域法律知识库
- 复现多轮 RAG 与 Agent Runtime 的离线评测

## 场景标签

`RAG` `知识图谱` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **基于四层法律知识图谱驱动的多轮主动追问、要件缺口收敛与生产级 Agent 运行时平台**
> L7: 本项目打通了从**“图谱驱动主动反问（Agent → User）”**、**“多轮连续追问双通道检索（User → Agent）”**到**“长程办案独立 Agent Runtime”**的完整工程闭环：
> L24: 系统**不把“解析、追问、检索、审核”拆成冗余的高延迟串行多角色流水线**，而是采用**单主控状态化 Legal Agent + 显式图谱拒答/追问决策模块（Graph-Guided Abstention & Clarificat

## 星数曲线

```mermaid
xychart-beta
    title "Xqqqskye/legal-rag-experiment-platform 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 77 --> 79
    line [78, 78]
```

2026-12-31 78 → 2027-01-01 78（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3e8a214f58cb` · [字段定义](../../DATASET.md)*
