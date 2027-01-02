# stevenn/ctxlayer

⭐ 16 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/stevenn/ctxlayer) · 个人维护

**组织级 MCP 网关：为所有 agent 提供统一文档、技能与工具上下文**

以单个 Cloudflare Worker 运行的 agent 上下文层：`/mcp` 端点代理上游 MCP 服务器（按团队/产品/角色授权，凭据 AES-GCM 加密）、托管组织技能（playbook）、提供混合 RAG 文档库（Vectorize + LLM 查询改写 + 交叉编码器重排）、HTML 工件发布、用量记录与审计日志。自带 React SPA 管理界面与 OAuth 提供方，原生支持 OKF 格式导入导出。面向需要为组织内所有 agent 统一上下文与凭据管理的团队，本地开发用 bun + miniflare，无 Cloudflare 账号可离线跑部分功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 代理上游 MCP 服务器并以命名空间工具暴露，按角色/团队做可见性 ACL
- 混合 RAG 文档搜索（dense+lexical、LLM 查询改写、交叉编码器重排）
- HTML 工件永久发布，带评论、共享数据与签名 URL 隔离
- 原生支持 Open Knowledge Format (OKF) 导入/导出/git 回写

## 适用场景

- 统一管理组织内所有 agent 可用的 MCP 工具与凭据
- 沉淀组织 playbook 技能供 agent 按需加载
- 搭建带 RAG 搜索的团队文档库并与 git 仓库同步
- 让 agent 发布可评论、可共享的 HTML 报告页面

## 场景标签

`RAG` `模型网关` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: ctxlayer is an agent context layer: one MCP endpoint that gives every agent in
> L17: - **proxies other MCP servers** under namespaced tools, with per-user
> L66: > clients is the **MCP** surface (`/mcp`) plus the OAuth provider.

## 星数曲线

```mermaid
xychart-beta
    title "stevenn/ctxlayer 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12 --> 17
    line [13, 15, 16, 16]
```

2026-12-03 13 → 2027-01-02 16（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c85ce5296cc2` · [字段定义](../../DATASET.md)*
