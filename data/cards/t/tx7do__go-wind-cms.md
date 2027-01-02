# tx7do/go-wind-cms

⭐ 233 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/tx7do/go-wind-cms) · [官网](https://www.gowind.cloud/cms/intro.html) · 个人维护 · 中文 README

**自托管 AI 内容中枢：面向内容团队实现创作协作与多平台发布**

基于 Go（go-kratos + Ent + Protobuf）的自托管 CMS 平台，核心功能包括：10 平台社交分发（定时发布、状态机重试）、内置 ygo CRDT 引擎的实时协同编辑、pgvector RAG 知识库、8 节点可视化 AI Agent 编排画布（含 SSE 追踪与人工审批节点）、文本转只读 SQL、语义搜索与一键内容生成；多租户 RBAC、AK/SK、配额与备份。一个后端可服务 React/Vue/Taro/Flutter 四套前端，另附 go-kratos 微服务架构参考实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 节点可视化 AI Agent 编排画布，含 SSE 追踪、运行台账与 token 计量
- 上传 txt/md/docx/pdf 自动分块向量化入 pgvector 的 RAG 知识库
- 一个 Go 后端服务 React/Vue/Taro/Flutter 四套前端
- 10 平台社交分发与可视化发布日历

## 适用场景

- 团队内容创作与多人实时协作编辑
- 一次发布同步到微博、Telegram、LinkedIn 等多平台
- 用知识库 RAG 和 AI 生成辅助写稿
- 自托管多租户内容管理与 API 分发

## 场景标签

`RAG` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: **Open-source, self-hosted AI content hub & multi-channel publishing platform.**
> L27: - **Built-in AI Workspace (cloud or local Ollama)** — Visual 8-node **AI Agent orchestration** canvas (`start / kno

## 星数曲线

```mermaid
xychart-beta
    title "tx7do/go-wind-cms 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 232 --> 234
    line [233, 233]
```

2026-12-31 233 → 2027-01-02 233（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `462d66174539` · [字段定义](../../DATASET.md)*
