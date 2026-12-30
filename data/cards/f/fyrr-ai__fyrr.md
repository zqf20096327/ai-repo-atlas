# fyrr-ai/fyrr

⭐ 17 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/fyrr-ai/fyrr) · [官网](https://fyrr.dev) · 组织维护

**给团队和 AI agent 的无服务器检索层：S3 存储即索引**

fyrr 提供全文与向量混合检索，作为团队及其 agent 的上下文层：通过 57 个连接器同步 Notion、Jira、Slack、Gmail 等应用内容，写入者将内容、向量、全文索引、权限与版本发布到 S3 存储桶，读取者无需数据库即可从桶中应答，README 称百万文档检索约 13 ms。按应用权限过滤结果，支持从笔记本个人使用扩展到带登录的公司部署。本地快速启动需 Docker Compose 2.23.1+，首次启动下载 667 MB；另有 fyrr 服务器、Keycloak 登录等可选部署形态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无数据库架构：内容、向量、索引、权限发布到一个 S3 桶
- 57 个连接器，其中 29 个每日对真实服务测试
- 按各应用权限过滤结果，同步后收回的访问随之失效
- 通过 MCP 接入 Claude Code、Codex、Cursor 等 agent

## 适用场景

- 让 coding agent 检索团队笔记和工单获取上下文
- 在不搭建数据库的情况下为团队建立企业搜索
- 多人共用一个 S3 桶并按个人权限隔离检索结果

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L8: fyrr is open source full-text and vector search for teams and their agents: blazing fast, scalable
> L9: and cheap. Connect your apps, index them in your own S3 bucket and get the right context from a
> L63: Your apps feed any number of writers. They publish content, vectors, full-text index, permissions and every version
> L101: MCP tools · HTTP API

## 星数曲线

```mermaid
xychart-beta
    title "fyrr-ai/fyrr 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-28", "2026-12-30"]
    y-axis "stars" 12 --> 18
    line [13, 14, 15, 16, 17, 17]
```

2026-12-01 13 → 2026-12-30 17（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `869d036ca824` · [字段定义](../../DATASET.md)*
