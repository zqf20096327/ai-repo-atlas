# yehuoshun/yuque-ai-mcp

⭐ 17 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/yehuoshun/yuque-ai-mcp) · 个人维护 · 中文 README

**面向 AI 客户端的语雀 MCP Server，65 个工具覆盖全功能**

基于 Model Context Protocol 构建的语雀（Yuque）MCP Server，提供 65 个细粒度工具，分布于文档、知识库、目录、搜索、统计、小记、回收站、上传、画板、书架等 13 个域；其中 45 个走语雀 OpenAPI（Token 鉴权），20 个走 Web API（Cookie + csrf 鉴权）。支持 stdio 与 HTTP SSE 双传输，HTTP 模式强制要求共享访问令牌；导出默认沙箱限制在工作目录内，网页导入仅接受公开 URL。附 67 篇 agent 使用指南的技能层，npm 发布，需 Node 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 65 个工具覆盖 13 个域（45 OpenAPI + 20 Web API）
- stdio + HTTP SSE 双传输，共享工具注册表
- 导出默认沙箱化，仅可写当前工作目录且不覆盖已有 Markdown
- 附 67 篇面向 AI agent 的使用指南（技能层）

## 适用场景

- 让 MCP 客户端读写和管理语雀文档与知识库
- 批量导出知识库为按目录结构组织的 Markdown
- 对团队/成员/知识库/文档做统计数据查询
- 通过回收站工具恢复或彻底删除语雀内容

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L13: A full-featured Yuque (语雀) MCP Server built on the Model Context Protocol. Provides 65 fine-grained tools across 13
> L18: - **Dual transport** — stdio + HTTP SSE, shared registry, zero downtime on reload
> L100: **Auth split**: 45 tools use the OpenAPI (`X-Auth-Token`); 20 are Web API requiring Cookie + `x-csrf-token` — `web

## 星数曲线

```mermaid
xychart-beta
    title "yehuoshun/yuque-ai-mcp 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-15", "2026-12-21", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 18
    line [10, 11, 14, 15, 16, 17, 17]
```

2026-12-04 10 → 2027-01-02 17（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ca5f07046284` · [字段定义](../../DATASET.md)*
