# tx7do/go-wind-cms

⭐ 233 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/tx7do/go-wind-cms) · [官网](https://www.gowind.cloud/cms/intro.html) · 组织维护 · 中文 README

**自托管 AI 内容中心：协作编辑、RAG 与 10 平台分发**

基于 Go（go-kratos、Ent、Protobuf）的自托管内容管理与多渠道发布平台，一个后端同时服务 React(Next.js)、Vue(Nuxt)、Taro 小程序与 Flutter 四类前端。AI 部分：可视化 Agent 编排画布（8 种节点、SSE 追踪、token 计量）、pgvector RAG 知识库、自然语言转只读 SQL、语义搜索与一键内容生成，模型接入 OpenAI 兼容端点或本地 Ollama。另含 CRDT 实时协作编辑、多租户 RBAC、AK/SK 凭证、24 表备份恢复。安装需 Go 1.25+、Docker、Node.js 20.19+。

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

- 可视化 AI Agent 编排画布（8 种节点）与 SSE 实时追踪
- pgvector RAG 知识库，支持 txt/md/docx/pdf 向量化
- 内嵌 Go CRDT 引擎 ygo 实现实时协作编辑与共享光标
- 10 个社交平台分发，含状态机重试与互动快照

## 适用场景

- 团队自托管 CMS 并向 Web、小程序、App 多端发布内容
- 把知识库文档向量化后接入聊天问答
- 一套内容定时分发到微博、微信公众号、Telegram 等平台
- 多人实时协作撰写并追踪版本差异

## 场景标签

`RAG` `语义搜索` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L6: One Go backend powering **Web**, **WeChat Mini Program**, and **Flutter App** — with built-in **real-time co-editing
> L26: - **Built-in AI Workspace (cloud or local Ollama)** — Visual 5-node **AI Agent orchestration** canvas (`start / kno
> L29: - **Production-ready Go foundation** — Built on `go-kratos`, `Ent`, and `Protobuf` with multi-tenancy, RBAC, AK/SK 

## 星数曲线

```mermaid
xychart-beta
    title "tx7do/go-wind-cms 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 232 --> 234
    line [233, 233]
```

2026-12-31 233 → 2027-01-01 233（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `d13d5c9fe900` · [字段定义](../../DATASET.md)*
