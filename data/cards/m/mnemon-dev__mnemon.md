# mnemon-dev/mnemon

⭐ 802 · Go · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/mnemon-dev/mnemon) · [官网](https://mnemon.dev) · 组织维护 · 中文 README

**为 AI agent 提供跨会话持久记忆的本地 CLI 基础设施**

以单个二进制提供的 agent 记忆基础设施，包含三个独立工具：Memory（跨会话保存、链接与召回知识，含本地网页图谱浏览）、Index（本地会话与文档的全文检索和只读 SQL）、Horizon（带引用的版本化记录组织）。采用 LLM-Supervised 模式：宿主 LLM 负责记忆判断（记什么、如何链接、何时遗忘），二进制负责确定性计算（存储、图索引、搜索、衰减）。通过 mnemon setup 命令向十余种 agent 运行时部署技能与生命周期钩子。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM-Supervised 架构：宿主 LLM 做记忆判断，二进制做确定性存储/图索引/搜索
- remember/link/recall 三原语构成 intent-native 记忆协议，输出结构化 JSON
- 支持 Claude Code、Codex、Cursor、OpenClaw、DSH 等 15+ agent 运行时的一键集成
- 内置本地 Web 工作台（mnemon web）浏览记忆库与关系图谱

## 适用场景

- 让编码 agent 在多次会话间记住决策及其演变过程
- 通过全文检索查找本地会话与文档内容并对照原文核验
- 以知识图谱形式浏览和审查 agent 积累的记忆资产
- 给 Claude Max/Pro 订阅用户免去额外 API key 的记忆方案

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16:  Memory infrastructure for AI agents
> L36: Most memory tools embed their own LLM inside the pipeline. Mnemon takes a different approach: **your host LLM is th
> L22: Mnemon helps agents remember decisions across sessions, find the conversation behind a decision and follow how it c

## 星数曲线

```mermaid
xychart-beta
    title "mnemon-dev/mnemon 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 727 --> 808
    line [733, 737, 746, 748, 750, 751, 752, 753, 755, 756, 759, 761, 766, 770, 771, 773, 775, 776, 779, 780, 792, 795, 798, 800, 802, 802]
```

2026-11-24 733 → 2026-12-23 802（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `000f4c40ef69` · [字段定义](../../DATASET.md)*
