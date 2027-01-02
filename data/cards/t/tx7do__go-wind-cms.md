# tx7do/go-wind-cms

⭐ 233 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/tx7do/go-wind-cms) · [官网](https://www.gowind.cloud/cms/intro.html) · 个人维护 · 中文 README

**自托管 Go CMS：AI 辅助创作、协同编辑与 10 平台分发**

基于 go-kratos/Ent/Protobuf 的 Go 微服务内容平台，单后端同时服务 React(Next.js)、Vue(Nuxt)、Taro 小程序与 Flutter 四类前端。内置实时协同编辑（ygo CRDT 引擎）、pgvector RAG 知识库、8 节点可视化 AI Agent 编排画布、AI 文本生成与 Text-to-SQL；内容可即时或定时分发到 Bluesky、微博、微信公众号等 10 个平台。支持多租户 RBAC、AK/SK、配额与备份。MIT 许可，需 Go 1.26+、Docker、Node.js/pnpm 本地部署。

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

- 可视化 8 节点 AI Agent 编排画布，SSE 实时追踪与 token 计量
- pgvector RAG 知识库与全局 Ctrl+K 语义搜索
- 10 平台社交分发：定时发布、状态机重试、互动快照
- 一个 Go 后端配四套现成前端（Next.js/Nuxt/Taro/Flutter）

## 适用场景

- 自托管管理博客/官网内容并一键分发到多个社交平台
- 团队实时协同编辑与版本快照管理
- 上传文档建知识库，通过 RAG 问答辅助创作
- 多端（Web/小程序/App）复用同一内容源

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: **Open-source, self-hosted AI content hub & multi-channel publishing platform.**
> L26: - **Built-in AI Workspace (cloud or local Ollama)** — Visual 8-node **AI Agent orchestration** canvas (`start / kno
> L169: |Core CMS|Posts, categories, tags, comments, multi-site, native i18n, redirects (nginx map export), form submissio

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `0539805f0251` · [字段定义](../../DATASET.md)*
