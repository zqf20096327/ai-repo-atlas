# kubedoio/rustchat

⭐ 53 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/kubedoio/rustchat) · [官网](https://rustchat.io) · 组织维护

**为技术团队提供自托管的实时沟通基础设施（含 AI Agent）**

Rust 后端 + Vue 前端的自托管团队沟通系统，覆盖频道、线程、私信、文件共享、语音通话与屏幕共享，提供 OAuth/OIDC SSO、角色权限、审计日志与 API key。后端含 Agent Runtime，支持 OpenAI 或自定义模型、S3/本地文档同步的 RAG 知识库（pgvector 语义检索）与 Tavily 服务端搜索工具，并提供用量与反馈统计。当前处于 Public Preview / Active Development 阶段，官方建议生产环境先行测试；SAML/LDAP、插件运行时、联邦等未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自托管部署：单个 Docker Compose 文件启动，官方称 2GB VPS 可运行
- AI Agent 作为频道原生参与者，支持 OpenAI 或自定义模型接入
- RAG 知识库：S3/本地文件夹同步文档，pgvector 语义索引检索
- 提供 Mattermost 兼容 API（/api/v4），可复用 Mattermost 移动客户端

## 适用场景

- 技术团队自托管替代方案，掌控沟通数据与部署模型
- 为团队频道配置响应 @提及 的 AI 助手并接知识库
- 小团队快速搭建含语音通话与文件共享的内部沟通平台

## 场景标签

`AI 助手` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L4: RustChat is an open-source communication system with a Rust backend and a Vue web client. It is designed for teams t
> L70: ### AI Agents & Ecosystem
> L251: ### AI Agents & Ecosystem ✅

## 星数曲线

```mermaid
xychart-beta
    title "kubedoio/rustchat 星数(近 8 点)"
    x-axis ["2026-11-28", "2026-12-05", "2026-12-14", "2026-12-16", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 47 --> 54
    line [49, 48, 49, 50, 51, 52, 53, 53]
```

2026-11-28 49 → 2026-12-27 53（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `044cb6b7157b` · [字段定义](../../DATASET.md)*
